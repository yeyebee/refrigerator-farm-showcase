# 사고 대응 및 다층 방어망 구축

실 운영 device `D-23A08CD8` 에서 발생한 두 건의 사고 (18시간 냉각 폭주, 2시간 18분 네트워크 단절) 를 분석하고 그 결과 구축된 5중 다층 방어망을 소개합니다.

---

## 개요

냉장고팜 첫 필드 배포 device 인 `D-23A08CD8` 는 24시간 무인 운영되던 중 두 건의 심각한 사고를 겪었습니다.

| 사고 | 일시 | 지속 | 핵심 증상 |
|---|---|---|---|
| #1 | 2026-05-17 16:06 ~ 05-18 10:14 | **18h 7m** | Nano 센서 freeze → 냉각 릴레이 18시간 ON → 챔버 내부 결빙 |
| #2 | 2026-06-02 09:08 ~ 11:27 | **2h 18m** | P4 WiFi/MQTT reconnect stuck → 자동제어 불가 → **22°C → 32°C 폭주** |

두 사고 모두 "부품은 살아있는데 전체는 죽어있는" 부분 실패 (partial failure) 였고, **하드웨어 하나가 실패해도 다음 층이 잡아주는** 방어망 부재가 공통 root cause 였습니다. 사후 대응으로 펌웨어 3개층 + 백엔드 1개층 + 운영 1개층, 총 **5중 방어망** 을 구축했습니다.

---

## 사고 #1 — 18시간 cooling stuck (2026-05-17)

### 증상

- P4 디스플레이는 `24°C / 100% humidity` 정상 표시
- 실제 챔버 내부는 0°C 이하 (결빙 확정)
- 냉각 릴레이 (GPIO 5) 가 **18시간 7분 연속 ON**
- 5초 간격 sensor publish 는 정상적으로 backend 에 도달 중 (12,989 row)
- 다른 GPIO (FAN 등) 는 정상적으로 duty cycle 토글 중 → **MQTT / actuator task 는 살아있음**

### 검출

- 자동 alert 없음 — sensor publish 가 계속 성공하고 있어 backend 관점에서 device 는 완전 정상
- **사용자가 챔버 확인 중 얼음 발견** → 사후 log 조사로 발견
- **backend 는 "sensor 값 자체가 이상하다" 는 감지 로직이 없었음** — publish 성공 = 정상 이라는 가정

### Root cause 분석

DB timeline 을 재구성해 정확한 시퀀스를 확정했습니다:

| 시각 | 이벤트 |
|---|---|
| 16:06:31 | sensor 정상 변동 (`t=23, h=100, co2=544`) |
| **16:06:36.906** | **sensor read freeze 시작** — 모든 값이 한 단계도 변하지 않음 |
| 16:06:38 | GPIO 5 (냉각) = true (자동제어가 stale 24°C 기준으로 발화) |
| 16:06–10:14 | 5초 간격 publish 12,989 row 지속, 그러나 payload 는 동일한 cache 반복 |
| 10:15:23 | 첫 reboot, `t=-1°C` (DHT11 underflow = 실제 0°C 이하) |
| 10:17:22 | 자동제어 첫 정상 발화 (GPIO 3 히터 ON) |

근본 원인은 **Nano `SensorManager` 의 SHT20 I2C 채널 stuck** 이었습니다.

```
[SHT20 (0x40)] ─I2C─ [Arduino Nano (ATmega328P)] ─UART─ [ESP32-P4] ─WiFi─ [backend]
       ↑
       └── I2C 버스 hang / SHT20 hardware freeze
```

- `sht.read()` 는 실패로 감지되지 않았거나, 실패 후에도 **이전 성공값을 그대로 반환**
- `currentReadings.temperature/humidity` 가 마지막 값에서 freeze
- UART publish task 는 살아있어서 stale cache 를 5초마다 P4 로 전송
- P4 → MQTT → backend 가 stale `24°C` 만 수신
- 자동제어 rule (`t < 22 = threshold − hysteresis`) 이 영원히 불성립 → 냉각 OFF 트리거 미발화 → 18시간 냉각 ON 유지

부수적으로 backend 측에서도 **잠재 사고 path** 를 발견했습니다:
- `broker.ts` 의 `latestRule` 매칭에 `threshold` 필드가 포함 → frontend 에서 threshold 를 편집하면 cache mismatch → 평가 자체 skip → GPIO stuck
- `index.ts` 의 manual control handler 가 `auto_control_rules[].enabled = false` 를 **영구 변경** → 한 번 manual 을 누르면 자동제어가 영구 죽음

### 적용된 hot-patch — 10건

**Firmware 측 (5건)** — Nano 와 P4 에 각 방어층 추가:

| 파일 | 변경 | 방어 대상 |
|---|---|---|
| `nano/sensor_manager.cpp:94-119` | SHT20 30회(5분) 연속 실패 → reboot / temp+humi 90회(15분) identical → reboot | 센서 freeze / I2C stuck |
| `nano/nano.ino:55,131` | `wdt_enable(WDTO_8S)` + loop 끝 `wdt_reset()` | 코드 hang (Wire 무한 hang) |
| `nano/nano_uart_protocol.cpp:127,158` | `sendSensorData` / `sendHumiData` 의 humidity 0-100 cap (NaN/음수 포함) | UART 값 sanitize |
| `p4/main/link_uart.c:104,150` | UART humidity 0-100 cap (0x11, 0x01 path) | old fw / noise 방어 |
| `p4/sdkconfig.defaults:59` | `CONFIG_ESP_TASK_WDT_PANIC=y` | P4 본체 TWDT 발동 시 즉시 reboot |

**Backend 측 (5건)** — 사고 시퀀스에서 밝혀진 부수 bug + stuck detection:

| 파일 | 변경 |
|---|---|
| `broker.ts:~2261` | `latestRule` 매칭에서 `threshold` 키 제거. cache mismatch 차단 |
| `broker.ts:~1455` | sensor freeze 안전망 — 같은 signature 10분 → warn, 30분 → critical 로그 |
| `index.ts:~5742` | manual control 후 `enabled=false` 영구 변경 path 제거. 5분 TTL lockout 으로 대체 |
| `recentlyHandler.ts:380` | 강우/강설 센서 humidity 0-100 cap |
| `recentlyHandler.ts:405` | Modbus 토양센서 soil_humidity 0-100 cap |

### 핵심 코드 발췌

**Nano — 사고 패턴 직접 방어 (`sensor_manager.cpp`)**

```cpp
/* ── 펌웨어 freeze 감지 임계값 (18h cooling stuck 사고 재발 방지) ─────
   - SHT_FAIL_REBOOT_THRESHOLD: sht.read() 가 N회 연속 실패
   - IDENTICAL_REBOOT_THRESHOLD: temp+humi 가 정확히 같은 값으로 N회
   SENSOR_READ_INTERVAL = 10s 기준 → 30회 = 5분 / 90회 = 15분.
   둘 다 감지되면 WDTO_15MS 로 강제 reboot (Wire 가 hang 한 상태에서도
   인터럽트 무관하게 동작). */
static const uint16_t SHT_FAIL_REBOOT_THRESHOLD  = 30;   // 5분
static const uint16_t IDENTICAL_REBOOT_THRESHOLD = 90;   // 15분

bool SensorManager::update()
{
    bool shtOk = sht.read();
    /* 안전망 #1: SHT20 read 가 5분(30회) 연속 실패 → 강제 reboot. */
    if (!shtOk) {
        if (++s_consecutiveShtFails >= SHT_FAIL_REBOOT_THRESHOLD) {
            wdt_enable(WDTO_15MS);
            while (1) { /* WDT reboot */ }
        }
    } else {
        s_consecutiveShtFails = 0;
    }
    float temp = shtOk ? sht.getTemperature() : currentReadings.temperature;
    float humi = shtOk ? sht.getHumidity()    : currentReadings.humidity;

    /* 안전망 #2: 성공한 read 이지만 temp+humi 가 15분(90회) 동안 정확히
       동일 → 센서 stuck (5-17 D-23A08CD8 18h 사고 패턴). 강제 reboot. */
    if (shtOk) {
        if (s_haveLastSample && temp == s_lastSampleTemp
                             && humi == s_lastSampleHumi) {
            if (++s_identicalCount >= IDENTICAL_REBOOT_THRESHOLD) {
                wdt_enable(WDTO_15MS);
                while (1) { /* WDT reboot */ }
            }
        } else {
            s_identicalCount = 0;
            s_lastSampleTemp = temp;
            s_lastSampleHumi = humi;
            s_haveLastSample = true;
        }
    }
    ...
}
```

두 가지를 모두 감지합니다:
- **명시적 실패** (`sht.read() == false`) 가 5분 지속되면 I2C 버스 stuck 으로 판정
- **명시적 실패는 없지만 값이 얼어있음** (같은 float 값이 15분간 반복) 은 SHT20 chip freeze 로 판정

두번째가 이번 사고의 핵심 패턴이었습니다. `sht.read()` 는 "성공" 을 반환하지만 실제 값은 chip 내부에서 얼어있는 상황이라, 명시적 error handling 만으로는 잡히지 않습니다.

**Nano — 코드 hang 방어 (`nano.ino`)**

```cpp
void setup() {
    /* WDT: reboot 직후 OS 가 WDT 살린 상태로 진입할 수 있어 disable 먼저. */
    wdt_disable();
    ...
    /* 8초 WDT: loop 가 8s 이상 hang 하면 자동 reboot.
       CO2 pulseIn(1.3s), SHT20 (~85ms), TSL2591 (100ms) 합쳐도 1.5s 미만 —
       안전. I2C 버스 stuck (Wire 무한 hang) 같은 펌웨어 freeze 시 회복. */
    wdt_enable(WDTO_8S);
}

void loop() {
    sensors.update();
    ...
    /* WDT kick — loop 한 cycle 정상 종료 시 reset. 8s 이상 hang 시 자동 reboot. */
    wdt_reset();
}
```

**Nano — humidity sanitize (`nano_uart_protocol.cpp`)**

```cpp
void NanoUARTProtocol::sendSensorData(const SensorReadings& data) {
    uint8_t packet[SENSOR_PACKET_SIZE];
    ...
    /* humidity 0-100 cap. SHT20 NaN/이상값 → P4 디스플레이 >100 표시 방지.
       (uint8_t) 직접 캐스트 시 100.5 → 100 OK 지만 200.7 → 200 으로 잘못
       표시되던 버그. */
    float h = data.humidity;
    if (isnan(h) || h < 0.0f)     h = 0.0f;
    else if (h > 100.0f)           h = 100.0f;
    packet[3] = (uint8_t)h;
    ...
}
```

**P4 — TWDT panic (`sdkconfig.defaults`)**

```
CONFIG_ESP_TASK_WDT_PANIC=y
```

한 줄이지만 의미가 큽니다. 기본값은 TWDT 발동 시 warning 만 찍고 계속 실행합니다. `PANIC=y` 로 바꾸면 즉시 panic + reboot 이 걸려, P4 본체 code hang 이 있어도 최대 몇 초 안에 회복됩니다.

---

## 사고 #2 — 2h18m network stuck + 32°C 폭주 (2026-06-02)

### 증상

- 09:08:27 이후 **2시간 18분 29초 동안 publish 0건**
- WiFi 자체는 연결 상태, MQTT reconnect 만 stuck
- **자동제어 cooling 미발화** → 환경 온도 22°C → **32°C 폭주** (사용자 현장 관찰)
- P4 메인화면 WiFi 버튼은 여전히 "연결됨" 표시 (실제로는 MQTT 단절)
- 알림톡 미발송 → 사용자에게 즉시 도달 안 됨

### 검출

- Backend 는 offline threshold (10분) 을 넘겨 offline 판정은 했으나 **알림톡 발송 실패**
- 알림톡 whitelist 에 `smartfarm-kit-v3` type 이 누락되어 있었음
- **사용자가 원격 로그인 후 발견** — 온도가 이상하다는 다른 경로 신호로

### DB 로 확정한 단절 갭

```sql
WITH s AS (
  SELECT created_at,
         created_at - LAG(created_at) OVER (ORDER BY created_at) AS gap
    FROM sensor_data
   WHERE device_id='D-23A08CD8'
     AND created_at BETWEEN '2026-06-02 08:00+09'
                        AND '2026-06-02 13:00+09'
)
SELECT to_char(created_at AT TIME ZONE 'Asia/Seoul','HH24:MI:SS'),
       EXTRACT(EPOCH FROM gap)::int
  FROM s WHERE gap > INTERVAL '15 seconds';
-- 09:00:54    50s    (normal jitter)
-- 09:01:59    19s    (normal jitter)
-- 11:27:15  8329s    ← 단일 갭 2h 18m 29s
```

### Root cause — 4건

**#1 알림톡 미발송** (운영자 인지 지연의 직접 원인)

Backend 의 `shouldSendAlimtalk` type whitelist 에 `smartfarm-kit-v3` 가 빠져있었습니다:

```ts
// 사고 시점 (수정 전):
const shouldSendAlimtalk = deviceType && [
  'smartfarm-cmd', 'smartfarm-log', 'smartfarm-nut',
  'smartfarm-cmd-v2', 'smartfarm-log-v2'
].includes(deviceType)
// device.type = 'smartfarm-kit-v3' → false → 알림톡 skip
```

**#2 27°C 자동 cooling 미발화** (32°C 폭주의 직접 원인)

KITV3 의 nano 측 자체 자동제어는 **FAN 만 다루고 cooling 은 backend cmd 만 따릅니다**:

```cpp
// nano/auto_controller.cpp:51-55
if (sensor.temperature >= AUTO_TEMP_THRESHOLD) actuators->setFan(true);
else                                            actuators->setFan(false);
// setCoolingRelay() 호출 0건
```

MQTT 단절 → cmd 미도착 → cooling 발화 불가 구조입니다.

**#3 P4 메인 WiFi 버튼 미동기** (운영자 현장 인지 실패)

`WIFI_EVENT_STA_DISCONNECTED` 핸들러가 네트워크 페이지의 작은 상태 라벨만 갱신하고 **메인 화면 WiFi 버튼은 갱신 안 함** — 사용자가 P4 를 봐도 단절을 인지 못 함.

**#4 P4 WiFi/MQTT reconnect stuck** (사고 자체의 직접 원인)

- 다른 device 는 정상 → ISP/AP 전체 단절 가능성 낮음
- 표준 ESP32 reconnect 정책 (`keepalive=25s`, `reconnect_timeout=3s`) 로는 1분 내 복구해야 정상 — **2h 18m 은 abnormal**
- 추정: keepalive 미응답 후 socket 만 stale, MQTT task 는 살아있어 publish 가 silent fail

### 적용된 fix — 4건

| 파일 | 변경 |
|---|---|
| `backend/utils/kakaoAlimtalk.ts:489` | type whitelist 에 `'smartfarm-kit-v3'` 추가 |
| `p4/main/link_wifi.c` — DISCONNECTED | `ui_app_wifi_set_status(false, NULL)` 호출 추가 |
| `p4/main/link_wifi.c` — GOT_IP | `ui_app_wifi_set_status(true, ssid)` 호출 추가 |
| `p4/main/link_backend.c` — publish_task | MQTT disconnect 5분 지속 시 `esp_restart()` |

### 핵심 코드 발췌

**P4 — MQTT reconnect watchdog (`link_backend.c`)**

```c
/* FIX (2026-06-02): MQTT disconnect 가 이 시간 이상 지속되면 esp_restart().
 * D-23A08CD8 사고: WiFi+MQTT reconnect 가 2h18m stuck → 환경 32°C 폭주.
 * keepalive=25 + reconnect_timeout=3000 ms 라면 1분 안에 재연결 가능해야 정상.
 * 5분 으로 보수적 deadline 설정. backend_publish_task 가 250ms 마다 check. */
#define MQTT_RECONNECT_DEADLINE_MS (5 * 60 * 1000)

static volatile int64_t s_mqtt_disconnect_ms = 0;

static void backend_publish_task(void *arg)
{
    while (1) {
        int64_t now = esp_timer_get_time() / 1000;

        /* FIX (2026-06-02): MQTT reconnect watchdog.
         * MQTT_EVENT_DISCONNECTED 가 DEADLINE 이상 지속되면 esp_restart(). */
        if (s_mqtt_disconnect_ms != 0 &&
            (now - s_mqtt_disconnect_ms) >= MQTT_RECONNECT_DEADLINE_MS) {
            ESP_LOGE(TAG, "MQTT reconnect watchdog: %lld ms without reconnect,"
                          " restarting",
                     (long long)(now - s_mqtt_disconnect_ms));
            vTaskDelay(pdMS_TO_TICKS(500));   /* log flush */
            esp_restart();
        }
        ...
        vTaskDelay(pdMS_TO_TICKS(250));
    }
}
```

**P4 — WiFi 버튼 즉시 갱신 (`link_wifi.c`)**

```c
/* Disconnected */
if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_DISCONNECTED) {
    s_wifi_connected = false;
    link_backend_notify_wifi_down();

    /* FIX (2026-06-02): WiFi 버튼 라벨/색상 즉시 갱신.
     * D-23A08CD8 2h18m 단절 사고 시 메인 WiFi 버튼이 끊김을 반영 못 한 원인.
     * set_net_text() 는 네트워크 페이지의 상태 텍스트만 갱신하고
     * 메인 화면의 WiFi 상태 라벨 은 갱신하지 않음. */
    ui_app_wifi_set_status(false, NULL);
    ...
}

/* Got IP */
if (event_base == IP_EVENT && event_id == IP_EVENT_STA_GOT_IP) {
    ...
    /* FIX (2026-06-02): 메인 WiFi 버튼 라벨/색상 = 연결됨 + 녹색.
     * disconnect 측과 짝. */
    ui_app_wifi_set_status(true, s_wifi_ssid[0] ? s_wifi_ssid : NULL);
    ...
}
```

### 명시적 미해결

- **단절 동안 cooling 발화 불가** — nano 측 자동제어가 cooling 을 다루지 않는 본질은 유지. 이번 패치는 단절 시간 자체를 5분 이내로 강제 단축 → 폭주의 상한을 만드는 방식
- **nano 측 cooling 자체 자동제어 추가는 별도 PR** — backend rule 과의 정책 동기화 (threshold/hysteresis 의 ground truth 위치) 결정 필요
- **32°C peak 시각 추정 불가** — 단절 중 sample 0건. 09:08~11:27 구간 어느 시점

---

## 결과적 다층 방어망

두 사고를 거치며 다음 5중 방어망이 구축되었습니다.

```
┌─────────────────────────────────────────────────────────────────┐
│ 1차: Nano temp+humi 15분 identical  → WDTO_15MS reboot          │
│      └─ 사고 #1 패턴 직접 방어 (센서 값 freeze)                 │
├─────────────────────────────────────────────────────────────────┤
│ 2차: Nano SHT20 read 5분 연속 fail  → WDTO_15MS reboot          │
│      └─ I2C 버스 stuck (명시적 실패로 잡히는 경우)              │
├─────────────────────────────────────────────────────────────────┤
│ 3차: Nano WDT 8s (wdt_enable + loop wdt_reset) → 자동 reboot    │
│      └─ 코드 hang, Wire 무한 hang, ISR 정지 등 광범위 방어       │
├─────────────────────────────────────────────────────────────────┤
│ 4차: P4 TWDT_PANIC → 즉시 panic + reboot                        │
│      └─ P4 본체 task hang, IDLE task starve                     │
├─────────────────────────────────────────────────────────────────┤
│ 5차: P4 MQTT disconnect 5분 → esp_restart()                     │
│      └─ 사고 #2 패턴 직접 방어 (silent socket fail)             │
├─────────────────────────────────────────────────────────────────┤
│ 6차: Backend offline 판정 + 알림톡·SMS·email 이중화             │
│      └─ 위 5개층이 모두 실패해도 사용자에게 도달                │
└─────────────────────────────────────────────────────────────────┘
```

### 층별 방어 대상 매트릭스

| 실패 모드 | 1차 | 2차 | 3차 | 4차 | 5차 | 운영 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| SHT20 chip freeze (값 동결) | ✔ |   |   |   |   | ✔ |
| I2C 버스 stuck (Wire hang) |   | ✔ | ✔ |   |   | ✔ |
| Nano loop 무한 hang |   |   | ✔ |   |   | ✔ |
| P4 task hang / IDLE starve |   |   |   | ✔ |   | ✔ |
| MQTT socket silent stale |   |   |   |   | ✔ | ✔ |
| WiFi 재연결 stuck |   |   |   |   | ✔ | ✔ |
| Backend evaluator bug |   |   |   |   |   | ✔ |

세로로 읽으면 **한 층이 방어하는 실패 모드 개수**, 가로로 읽으면 **하나의 실패 모드가 몇 개 층에 걸쳐 잡히는지** 가 보입니다. 대부분의 실패 모드가 최소 2개 층에 걸려있는 것이 이 방어망의 핵심 원칙입니다.

### "하나 실패해도 다음이 잡음" 원칙

- 1차가 5분 안에 못 잡으면 → 3차 WDT 가 8초로 잡음
- 3차가 못 잡으면 (예: ISR 자체는 살아서 WDT 는 kick 됨) → 4차 P4 TWDT 가 잡음
- 4차까지 못 잡으면 → 5차 MQTT watchdog 이 5분 안에 잡음
- 5차까지 못 잡으면 → 6차 backend 가 offline 판정 후 사용자 알림

각 층은 **다른 물리 계층 / 다른 코드베이스 / 다른 시간 스케일** 로 독립되어 있어, 한 층의 bug 가 다른 층에 전파되지 않습니다.

---

## 교훈

### 1. 동작한다 ≠ 24시간 안정

첫 사고 전까지 device 는 며칠 동안 정상 동작했고, "잘 돌아간다" 는 인상이 있었습니다. 24시간 무인 운영 환경에서는 **몇 초에 한 번씩 발생하는 low-probability 실패 mode 가 반드시 터진다**는 것을 배웠습니다. 통계적으로 하루 = 17,280개의 5초 tick 이고, 각 tick 에서 0.01% 확률의 실패도 하루에 1.7번 발생합니다.

### 2. 센서 freeze 는 error 로 안 잡힘

**Nano `sht.read()` 는 "성공" 을 반환**하지만 값은 얼어있었습니다. 대부분의 sensor library 는 "마지막 성공값을 유지" 를 default 로 하고, "값이 얼어있다" 는 상태를 반환하지 않습니다.

명시적 detect 를 위한 두 가지 패턴이 필요합니다:
- **동일 값 반복 카운터** — 정상 sensor 는 노이즈 때문에 float 값이 정확히 같을 확률이 극히 낮음
- **연속 실패 카운터** — 명시적 실패도 별도로 counting

### 3. 자동제어는 fail-safe 가 필요

두번째 사고의 핵심은 "통신이 끊긴 사이 어떻게 할 것인가" 였습니다. 냉장고팜에서는:
- **Fan** 은 nano 자체 자동제어로 계속 동작 (독립)
- **Cooling** 은 backend cmd 에만 의존 → 단절 시 발화 불가

이번 패치는 **단절 시간의 상한을 만드는** 접근 (5분 후 강제 reboot) 이지만, 근본적으로는 각 릴레이가 "통신 실패 default 동작" 을 선언적으로 갖는 것이 이상적입니다. 예: `heater` 는 통신 실패 시 default OFF, `fan` 은 통신 실패 시 마지막 상태 유지.

### 4. 알림 이중화

첫 사고에서는 알림 자체가 발동 안 됐고 (backend 에 stuck detect 로직 없음), 두번째 사고에서는 알림 로직은 있었지만 whitelist 미기입으로 **skip** 됐습니다. 사용자에게 도달할 때까지 여러 경로를 준비해두어야 합니다:

- 알림톡 (primary) → SMS (fallback) → email (final fallback)
- 각 경로가 서로 다른 provider / 다른 인증 / 다른 시스템 위에 있어야 상관 실패를 피함
- 알림톡 발송 로직에는 unit test 로 whitelist 정합성 강제 검증

### 5. 관측 가능성 (observability)

두 사고 모두 **timeline 을 DB 로 재구성** 하는 것으로 root cause 를 특정했습니다. Timescale hypertable 에 sensor / GPIO / auto_control_history / device_status_logs 를 **5초 tick 으로 기록**해둔 것이 없었다면 "왜 냉각이 18시간 켜져있었나" 는 영원히 미궁으로 남았을 것입니다.

- 각 sensor tick 마다 raw payload 저장 (aggregation 은 나중)
- GPIO 상태 변화 event 별 기록 (state history)
- 자동제어 rule 발화 시각 + 발화 이유 기록
- 사고 후 DB 조회만으로 시퀀스가 재구성될 수 있어야 함

---

## 관련 문서

- [architecture.md](architecture.md) — 하드웨어 3-tier 구조 (SHT20 → Nano → P4 → Backend)
- [../blog-post.md](../blog-post.md) — 사고 서사 상세 (블로그 포스트 원문)

---

*Case study: D-23A08CD8, 2026-05-17 & 2026-06-02*
