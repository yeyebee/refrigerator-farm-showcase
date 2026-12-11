# KITV3 냉장고팜 시스템 아키텍처

2026년 7월 완제품의 구성입니다. 후속 개발기의 제어 구조는 [냉장고팜 v5](v5.md)에서 볼 수 있습니다.

냉장고 형태의 스마트팜 완제품 KITV3 — Arduino Nano + JC-ESP32P4-M3 + ESP32-CAM 3-tier hardware 와 Wi-Fi 클라우드 backend 로 구성된 실동작 IoT 제품의 내부 구조를 정리한다.

---

## 1. 개요

**냉장고팜** (내부 코드명 `smartfarm-kit-v3`) 은 소형 냉장고 폼팩터의 스마트팜 완제품이다. 상단에 800×1280 세로형 터치 디스플레이, 내부에 SHT20 / TSL2591 / MH-Z19B 센서와 팬·히터·냉각·LED·물펌프 릴레이 5종, ESP32-CAM 카메라 1대를 담는다.

전기·기구 관점에서는 하나의 상자지만, 소프트웨어 관점에서는 세 개의 독립 MCU 가 각자의 책임만 지고 서로 UART 로 연결된 형태다.

- **Arduino Nano (ATmega328P)** — 센서 read + 릴레이 구동 + 자동제어 (독립 동작)
- **JC-ESP32P4-M3** — LVGL 로 그리는 사용자 UI + Wi-Fi 기반 backend 연결
- **ESP32-CAM (ESP32 + OV2640)** — MJPEG 스트림 서버

각 tier 는 통신 링크가 죽어도 나머지가 무너지지 않도록 설계되어 있다. Nano 는 P4 가 crash 해도 마지막 backend 설정을 유지하며 독립적으로 제어를 계속하고, CAM 은 P4 없이도 자기 Wi-Fi 로 MJPEG 을 서비스한다.

이 문서는 **legacy 운영 backend** (Node Express + Vite SPA) 와만 통신하는 형태를 다룬다. 이 냉장고팜은 KS X 3267 표준 스택 (별도 프로젝트) 과는 서사·저장소·프로토콜이 완전히 분리되어 있다 — 자세한 관계는 §10 을 보라.

관련 문서:
- [blog-post.md](../blog-post.md) — 개발·사고·수리 서사
- [incidents.md](./incidents.md) — 실측 사고 리포트 (18h freeze 사고 등)
- [firmware/README.md](../firmware/README.md) — 빌드·플래시 절차

---

## 2. 하드웨어 3-tier

```
┌──────────────────────────────────────────────────────────────────┐
│                       냉장고팜 (KITV3) 완제품                    │
│                                                                  │
│  ┌─────────────────┐    UART 115200bps    ┌──────────────────┐   │
│  │  Arduino Nano   │◄────binary frame────►│  JC-ESP32P4-M3   │   │
│  │  ATmega328P     │  (0xA5 ... 0x5A)     │  800×1280 LVGL   │   │
│  │                 │                      │                  │   │
│  │  I2C (SDA/SCL)  │                      │  ┌────────────┐  │   │
│  │   ├─ SHT20      │                      │  │  Wi-Fi via │  │   │
│  │   ├─ TSL2591    │                      │  │  ESP32-C6  │──┼───┼──► backend
│  │  PWM (D6)       │                      │  │ coprocessor│  │   │  (MQTT)
│  │   └─ MH-Z19B    │                      │  └────────────┘  │   │
│  │                 │                      │                  │   │
│  │  GPIO (릴레이)  │                      │  MIPI DSI + I2C  │   │
│  │   ├─ D3  Water  │                      │   ├─ JD9365 LCD  │   │
│  │   ├─ D10 Fan    │                      │   └─ GSL3680 TP  │   │
│  │   ├─ D8  Heater │                      │                  │   │
│  │   ├─ D12 Cool   │                      │  UART1 (CAM 진단)│   │
│  │   ├─ D9  LED    │                      │                  │   │
│  │   └─ D13 Buzzer │                      └──────────┬───────┘   │
│  │                 │                                 │           │
│  │  SoftSerial D4  │◄─UART (CAM IP relay)──┐         │ Wi-Fi     │
│  └─────────────────┘                       │         ▼ (LAN)     │
│                                            │  ┌───────────────┐  │
│                                            └──│  ESP32-CAM    │  │
│                                               │  OV2640       │  │
│                                               │  MJPEG :81    │  │
│                                               └───────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.1 Arduino Nano — 센서·릴레이 게이트웨이

역할: 물리 세계와 직접 접한다. 5V I/O 는 릴레이 모듈 (일반 4채널 5V 릴레이 보드) 을 별도 레벨 시프터 없이 그대로 트리거할 수 있고, ATmega328P 는 인터럽트/타이밍이 단순해 pulseIn 기반 CO2 측정 같은 blocking 계측에도 예측 가능한 동작을 보인다.

핀 매핑 (`nano_config.h`) 요약:

- **릴레이 GPIO**: D3 Water, D10 Fan, D8 Heater, D12 Cooling(콤프), D7 Cooling sync, D9 LED 12V, D13 Buzzer
- **I2C 센서**: SDA=A4 SCL=A5 — SHT20 (0x40) 온·습도, TSL2591 (0x29) 조도
- **CO2 PWM**: D6 — MH-Z19B pulseIn 폴링 (인터럽트 불가, 1.3 s timeout)
- **CAM relay SoftSerial**: D4 RX / D5 TX (CAM → Nano identity 채널)

**왜 Nano 인가**: P4 가 downstream MCU 없이 릴레이를 직접 몰 수도 있었지만, Nano 를 두면 (a) 릴레이 근처에 5V 로직을 배치해 배선이 짧아지고, (b) P4 crash 시에도 자동제어 loop 가 살아서 냉장고 내부 온도가 폭주하지 않는다. §7 에서 실측 사고와 이 다층 방어망을 다룬다.

### 2.2 JC-ESP32P4-M3 — HMI + Wi-Fi

역할: 사용자 UI 렌더링 + backend 링크. LVGL 로 800×1280 MIPI DSI 패널을 그리고, GSL3680 정전식 터치를 입력받는다. Wi-Fi 는 P4 자체에는 없고 온보드 ESP32-C6 coprocessor 를 통해 이뤄지는 특성 때문에, `esp_read_mac()` 대신 `esp_wifi_get_mac()` 으로 device_id 를 생성한다 (`link_backend.c:207` 주석 참조).

보드 정의 (`app_board.h`) 요약: MIPI DSI 2-lane / 1500 Mbps / DPI 60 MHz, RGB565, 논리 해상도 800×1280 세로. 터치는 I2C1 (SDA=7 SCL=8, 400 kHz, GSL3680 @ 0x40). Nano 링크는 UART2 (TX=37 RX=38, 115200), CAM 진단 링크는 UART1 (TX=35 RX=34).

Wi-Fi 는 stock ESP-IDF Wi-Fi + MQTT 클라이언트 그대로. 별도 protocol stack 을 얹지 않는다 — backend 가 이미 MQTT 기반이라 IDF 표준 컴포넌트로 충분했다.

### 2.3 ESP32-CAM — 로컬 카메라 서버

역할: OV2640 프레임을 뽑아 자기 Wi-Fi 로 MJPEG 스트림 서버를 띄운다. P4 에는 카메라 인터페이스가 없어 이렇게 분리했고, ESP32-CAM 은 카메라 붙은 저가 보드라는 목적에 딱 맞는다.

`cam_stream.c` 의 서버 사양:

```c
/**
 * MJPEG multiclient stream server (port 81)
 *
 * Architecture:
 *   cam_task    — captures frames at ~14 fps into a double-buffer
 *   stream_task — sends buffered frames to all connected clients
 *   server_task — accepts TCP connections, parses HTTP request line
 *
 * Endpoints:
 *   GET /mjpeg  → multipart MJPEG stream
 *   GET /mjpeg/1, /mjpeg/2, /mjpeg/3 → same stream (aliases)
 *   GET /jpg    → single JPEG snapshot then close
 */

#define FPS                 14
#define MAX_STREAM_CLIENTS  8
```

원래는 Arduino 기반이었으나 (Arduino ESP32 core 의 `esp_camera` 사용) 안정성·업데이트 편의를 위해 ESP-IDF 로 마이그레이션했다. IDF 로 옮긴 뒤 얻은 실익:

- OTA 컴포넌트 (`esp_https_ota`) 를 그대로 얹을 수 있어 카메라만 원격 업그레이드 가능
- FreeRTOS task 로 stream / capture / provisioning 을 분리 → 클라이언트 다수 (max 8) 붙어도 캡처 fps 가 흔들리지 않음
- Wi-Fi 이벤트 처리를 표준 event loop 로 통일

---

## 3. Nano ↔ P4 UART 링크

### 3.1 왜 자체 프로토콜인가

이 링크는 **완제품 내부에서만 흐르는 사설 링크**다. Modbus RTU · SLIP · MQTT-SN 같은 표준을 얹을 수도 있었지만:

- 상대는 이 세상에 오직 하나 (Nano ↔ P4), 이기종 상호운용 필요 없음
- ATmega328P 의 flash (32KB) 와 RAM (2KB) 이 빠듯 — 프레이머 · CRC · 슬레이브 스택을 얹으면 sensor read 로직이 밀림
- 필요한 대역폭이 초당 수십 바이트 수준 — 오버헤드 없는 최소 프레임이 압도적으로 유리

결과적으로 4~9 바이트 짜리 고정 길이 프레임 여러 종류를 두는 방식으로 굳었다. 헤더/푸터로 sync 를 잡고, 페이로드 길이는 타입 byte 로 결정한다.

### 3.2 프레임 포맷

```
┌──────┬──────┬─────────────────┬──────┐
│ 0xA5 │ type │  payload (0~6B) │ 0x5A │
│ HDR  │      │                 │ FTR  │
└──────┴──────┴─────────────────┴──────┘
```

`nano_config.h` 에 프레임/명령 코드가 모여 있다. 요약:

| Type | 총 길이 | 방향 | 페이로드 |
|---|---|---|---|
| `0x01` SENSOR_DATA (deprecated) | 9 B | N→P | temp(int8) humi(u8) lightH lightL co2H co2L |
| `0x02` STATE_DATA | 9 B | N→P | auto fan water heater led cooling |
| `0x10..0x13` 개별 센서 | 4~5 B | N→P | temp/humi/light/co2 각각 |
| `0x20` TSL_DEBUG | 9 B | N→P | full(u16) ir(u16) lux(u16) |
| `0xFF` / `0xFE` / `0xFD` CAM IP·MAC | 7/6/6 B | N→P | CAM 정체성 relay |
| `0x01..0x0F` 명령 | 3 B | P→N | water/fan/heater/led/cooling on-off, auto on-off, req-cam-info |

명령 코드는 페이로드가 없어 `{0xA5, cmd, 0x5A}` 3 byte 로 끝. 개별 센서 타입 (0x10~0x13) 을 도입한 이유는 초기 SENSOR_DATA (0x01) 프레임이 씹힐 때 4가지 값이 한꺼번에 갱신 안 되던 문제를 완화하기 위함이다.

### 3.3 CRC 없는 이유

일반 프로토콜이라면 checksum 이 필수지만, 이 링크에서는 뺐다:

- HDR/FTR 매칭이 이미 대략적인 sanity check 역할을 함
- 길이 mismatch (예: HDR 뒤 두 byte 째가 예상 type 이 아님) 는 parser 가 즉시 버림
- **범위 sanitizer 를 값 자체에 적용** — humidity 는 0-100 cap, CO2 는 0-5000 cap, 온도는 int8 clamp. 링크 노이즈가 있어도 UI 는 항상 물리적으로 말이 되는 값만 본다.

이 sanitizer 는 실제 UART noise 사고 fix 로 들어간 것이다 (`nano_uart_protocol.cpp:127`):

```c
/* humidity 0-100 cap. SHT20 NaN/이상값 → P4 디스플레이 >100 표시 방지.
   (uint8_t) 직접 캐스트 시 100.5 → 100 OK 지만 200.7 → 200 으로 잘못 표시되던 버그. */
float h = data.humidity;
if (isnan(h) || h < 0.0f) h = 0.0f;
else if (h > 100.0f) h = 100.0f;
packet[3] = (uint8_t)h;
```

### 3.4 P4 측 프레이머 + implicit ACK

`link_uart.c` 의 상태머신은 byte 단위로 돌면서 HDR 을 찾고, type byte 로 프레임 길이를 확정한 뒤 완성 프레임을 `process_packet()` 으로 넘긴다.

명시적 ACK 프레임은 없다. 대신 P4 가 명령을 보낼 때 "이 릴레이를 이 상태로 원한다" 는 **desired state** 를 기록해두고, Nano 가 2초마다 자발적으로 보내는 STATE (0x02) 프레임을 implicit ACK 로 취급한다 (`link_uart.c:32-40`):

- STATE 가 desired 와 일치 → 확정, 클리어
- 불일치 + timeout(10 s) 이내 → 명령 재전송, UI 는 desired 유지
- timeout 초과 → Nano 값 수용, `ack_timeout` 카운터 증가

별도 ACK 라운드트립 없이 명령 유실을 감지·자동 재전송하는 저비용 구조.

---

## 4. P4 ↔ Backend Wi-Fi

### 4.1 링크 요약

- **프로토콜**: MQTT (mosquitto broker), REST 는 OTA / claim 초기 부트스트랩용
- **Device ID**: `D-XXXXXXXX` (Wi-Fi MAC 하위 4 바이트 hex 대문자)
- **Auth**: hello 페이로드에 `claimToken` (기기 카테고리별 사전 발급 문자열) + `deviceId` + `mac`
- **QoS**: 대부분 0 — 손실은 다음 tick 텔레메트리로 자연 복구됨

### 4.2 MQTT 토픽 트리

```
d/{deviceId}/hello        ← P4 pub  (부트, 60s 주기 keepalive)
d/{deviceId}/tele         ← P4 pub  (센서, 5s 주기)
d/{deviceId}/status       ← P4 pub  (릴레이 상태, dirty 시 발행 + min 1.5s throttle)
d/{deviceId}/cmd          → P4 sub  (백엔드 → 릴레이 제어)
d/{deviceId}/claim        → P4 sub  (사용자 pairing 완료 신호)
d/{deviceId}/cfg          ← P4 pub  (P4 가 백엔드에 config write)
d/{deviceId}/cfg-ack      → P4 sub  (cfg 반영 결과)
d/{deviceId}/cfg-latest   → P4 sub  (백엔드가 push 하는 최신 cfg 스냅샷)
```

hello 페이로드 예 (`publish_hello`):

```c
snprintf(payload, sizeof(payload),
         "{\"claimToken\":\"%s\",\"deviceType\":\"%s\",\"deviceId\":\"%s\","
         "\"mac\":\"%s\",\"localIp\":\"%s\"}",
         CLAIM_TOKEN, DEVICE_TYPE, s_device_id, cam_mac, cam_ip);
```

- `CLAIM_TOKEN` — 이 완제품 라인의 사전 발급 문자열 (값은 싣지 않음)
- `DEVICE_TYPE` — `"smartfarm-kit-v3"`
- `cam_mac` / `cam_ip` — Nano 가 relay 해준 ESP32-CAM 주소 (사용자 UI 에서 카메라 URL 자동 조립용)

### 4.3 텔레메트리 payload

`tele` payload 는 4개 키만 담는다 — `t1` (°C), `h1` (%RH), `l1` (lux 0-65535), `c1` (ppm 400-5000). 키를 짧게 유지한 이유는 P4 heap 절약 + broker traffic 절감.

### 4.4 Reconnect watchdog

Wi-Fi 약한 환경에서 좀비 연결 (TCP 는 살아있지만 PUBACK 미도달) 을 빠르게 감지·회복하기 위해 keepalive 를 25 s 로 짧게 잡고 (`MQTT_KEEPALIVE=25`, `MQTT_TIMEOUT_MS=6000`, `MQTT_RECONNECT_MS=3000`), disconnect 지속 시간이 5 분을 넘으면 `esp_restart()` 로 하드 리셋한다. 다층 방어망 4차 레이어에 해당 — 첫 배포 유닛의 사고 (2 h 18 m reconnect stuck → 냉장고 폭주) 이후 도입.

### 4.5 Backend 스택 요약

이 냉장고팜이 붙는 backend 는 legacy 스택이다:

- **API 서버**: Node + Hono/Express 하이브리드 (`legacy/server/backend/`)
- **DB**: PostgreSQL + JSONB 텔레메트리 테이블 (compressed hypertable 없음)
- **Frontend**: Vite + React SPA (`legacy/server/frontend/`)
- **MQTT broker**: mosquitto bare metal, port 1883
- **배포**: VPS 상 pm2 + nginx reverse proxy

호스트/도메인은 `<service-host>` 로 익명화한다.

---

## 5. ESP32-CAM 스트림

### 5.1 CAM 자체 Wi-Fi 서버

`cam_stream.c` 는 자체 HTTP 서버 (port 81) 를 띄우고 `Content-Type: multipart/x-mixed-replace; boundary=frame` 형태로 다중 클라이언트에 fan-out (최대 8 클라이언트, 14 fps). 프레임 획득은 별도 `cam_task` 에서 double-buffer 로 돌려 클라이언트 수 변동에도 캡처 fps 유지.

프레임 크기 / 품질은 PSRAM 유무에 따라 자동 조정 — PSRAM 있으면 CIF·q24·fb=2, 없으면 QVGA·q12·fb=1 (`main.c:44-50`).

### 5.2 CAM ↔ Nano ↔ P4 identity 릴레이

CAM 은 자기 IP/MAC 을 Nano 쪽 SoftwareSerial 로 보낸다. Nano 는 그 값을 캐싱한 뒤 P4 에게 relay (5초마다 자동, 그리고 P4 가 `CMD_REQ_CAM_INFO` 로 요청할 때). 결과적으로 P4 는 자기 파워사이클 후에도 Nano 캐시에서 CAM 주소를 복구할 수 있다.

`nano.ino:141-149`:

```c
static void relayCamToP4(void) {
    unsigned long now = millis();
    while (camSerial.available() > 0) {
        handleCamByte((uint8_t)camSerial.read());
    }
    if ((s_hasCamIP || s_hasCamMAC) && (now - s_lastCamRelaySend) >= CAM_RELAY_REPEAT_MS) {
        if (s_hasCamIP) uartProtocol.sendCamIP(s_camIP);
        if (s_hasCamMAC) uartProtocol.sendCamMAC(s_camMAC);
        s_lastCamRelaySend = now;
    }
}
```

### 5.3 P4 webview 로 CAM 프레임 표시

P4 UI 에는 카메라 탭이 있는데, 여기서 CAM 의 MJPEG 을 직접 그려낸다. 이것이 가능한 이유는 P4 에 embedded chromium 이 없어도, MJPEG 자체가 boundary 로 구분된 JPEG 프레임 시퀀스라 LVGL 의 `lv_img` 로 프레임마다 decode → blit 만 하면 되기 때문이다. 별도 브라우저 없이 raw MJPEG frame 을 직접 소비한다.

CAM 이 발견되지 않을 때 UI 는 "카메라 오프라인" 상태를 표시하고, `link_uart_is_cam_online()` (30초 keepalive timeout) 으로 판정한다.

### 5.4 IDF 마이그레이션 이유

Arduino → IDF 로 옮긴 이유: (1) `esp_https_ota` 로 카메라 개별 업그레이드, (2) FreeRTOS task 로 stream/capture 분리 → 다중 클라이언트에도 캡처 fps 유지, (3) 다른 컴포넌트와 이벤트 loop / 로깅 통일.

---

## 6. LVGL UI 구조

### 6.1 디스플레이 스택

`display_stack.c` 의 부팅 순서:

```
1. LDO channel 3 (MIPI PHY 2.5V) 확보 + 150ms 안정화
2. MIPI DSI bus (2-lane, 1500 Mbps)
3. DBI IO (8-bit cmd/param)
4. 500ms power stabilization
5. JD9365 vendor panel 생성 + init sequence + retry (max 5회)
6. panel mirror(true, true)  ← 이 보드 특유의 스캔 방향
7. disp_on_off(true)
8. GSL3680 I2C 터치 (I2C1, SDA=7 SCL=8, 400kHz, 0x40)
```

panel 초기화가 실패할 수 있는 이유 (전원 인러시, DSI PHY 정착 시간 등) 로 5회 retry loop 가 감싸져 있다. `esp_lcd_new_panel_jd9365` → `panel_reset` → `panel_init` 이 다 성공해야 다음으로 넘어간다.

### 6.2 UI 레이아웃 / 폰트 / task 안전

`ui_app.c` 는 상단 탭바 + 하단 콘텐츠 영역 구조로 5개 탭을 관리:

- **Main** — 4개 게이지 카드 (온도/습도/CO2/조도) 2×2 grid + 릴레이 5종 status pill
- **Control** — 자동모드 스위치, 릴레이 수동 on/off, 임계값 슬라이더
- **Camera** — CAM MJPEG 프레임 embed, 오프라인 fallback
- **Config** — Wi-Fi provisioning, 스케줄, alarmRules, aiPreset, waterPumpCycle
- **Info** — device_id, MAC, IP, firmware, uptime, heap

색상 팔레트는 웹 목업 (`plant_chamber_final_v2.html`) 을 그대로 옮긴 화이트 베이스 (`CLR_BG=0xF4F4F4`, `CLR_ACCENT=0x111111`, red/green/orange 액센트).

한글 렌더링용으로 두 종의 서브셋 폰트를 flash 에 임베드 — 본문 14pt (`ui_font_kr_14`) 와 상태 chip 18pt (`ui_font_kr_18_chip`). LVGL `lv_font_conv` 로 사전 컴파일.

LVGL mutex 를 오래 잡으면 IDLE0 이 굶주려 TWDT panic 이 나므로, 긴 위젯 갱신은 mutex 를 풀었다 짧게 delay 후 다시 잡는 헬퍼 (`ui_lvgl_unlock_delay_relock()`) 로 처리한다.

---

## 7. 자동제어 로직 (Nano 단독)

### 7.1 왜 Nano 가 자동제어를 하는가

자동제어가 P4 에 있으면 P4 가 crash 하는 순간 냉장고 내부 물리 제어가 완전히 멈춘다. 냉장고 안이 여름 상온이 되면 식물 손실이 시작되므로, **자동제어는 반드시 마지막 tier 인 Nano 에 있어야** 한다는 결론이 나왔다.

P4 는 backend 로부터 임계값·주기 등 설정을 받아 Nano 에게 전달하는 역할만 한다. 설정 전달이 끊겨도 Nano 는 마지막 값을 유지한 채 계속 돌아간다.

### 7.2 AutoController 구조

`auto_controller.cpp` 는 3 가지 규칙을 3 초 tick 마다 평가한다:

```cpp
// === Temperature-based Fan Control ===
if (sensor.temperature >= AUTO_TEMP_THRESHOLD) actuators->setFan(true);
else                                            actuators->setFan(false);

// === Light-based LED Control ===
if (sensor.lightLevel >= AUTO_LIGHT_THRESHOLD) actuators->setLed(true);
else                                            actuators->setLed(false);

// === Interval-based Water Control ===
if (!wateringActive && (now - lastWaterCycle >= waterIntervalMs)) {
    wateringActive = true;  wateringStartTime = now;
    actuators->setWaterPump(true);
}
if (wateringActive && (now - wateringStartTime >= WATER_DURATION)) {
    wateringActive = false; lastWaterCycle = now;
    actuators->setWaterPump(false);
}
```

기본 임계값: `AUTO_TEMP_THRESHOLD=28°C`, `AUTO_LIGHT_THRESHOLD=300`, `AUTO_WATER_INTERVAL_MIN=30`, `WATER_DURATION=5000` (ms). P4 가 backend 로부터 받은 값으로 덮어쓸 수 있고, 그 값이 Nano 에 마지막으로 전달된 상태로 유지된다.

### 7.3 P4 crash 시 격리

P4 가 죽어도:

- Nano UART RX 는 idle 이 되지만 `receiveCommand()` 가 그냥 0 을 리턴할 뿐 loop 는 계속 돔
- Auto 모드가 ON 인 상태였다면 자동제어가 그대로 유지됨
- Auto 모드가 OFF 였다면 마지막 수동 상태 유지 (릴레이 GPIO 는 latch)
- P4 가 부팅 완료 후 재접속하면 STATE 프레임을 다시 발신해 UI 동기화

이 격리 덕분에 P4 firmware 업데이트 중 물리 제어가 끊기지 않는다.

### 7.4 5중 방어망

첫 배포 유닛의 사고 (18시간 sensor freeze → 냉장고 내부 32°C 폭주) 이후 도입된 다층 방어망:

```
1차: Nano temp+humi 15분 identical → reboot (사고 패턴 직접 방어)
2차: Nano SHT20 5분 fail → reboot (I2C 버스 stuck)
3차: Nano WDT 8s → reboot (코드 hang)
4차: P4 TWDT_PANIC → reboot (P4 본체 stuck)
5차: backend stuck-detection (legacy/server) — alert
```

1~3 차는 `sensor_manager.cpp:94-119` + `nano.ino:55,131`, 4차는 `p4/sdkconfig.defaults:57` `CONFIG_ESP_TASK_WDT_PANIC=y`, 5차는 backend hot-patch. 각 레이어 상세는 [incidents.md](./incidents.md) 참조.

---

## 8. P4 remote-webview (원격 지원)

### 8.1 서비스 개요

`legacy/webview/` 에 있는 별도 Node 서비스로, `<service-host>` 의 사용자 웹 UI 를 헤드리스 브라우저 (Puppeteer) 로 렌더링해 JPEG 프레임을 뽑아 HTTP 로 서비스한다. P4 는 이 서비스에서 프레임을 가져와 자기 LCD 에 그린다.

용도: 원격 지원 세션에서 엔지니어가 사용자 P4 화면 그대로를 볼 수 있게 하는 것이 아니라, **사용자 P4 가 웹 앱 화면을 실시간 미러링**할 수 있게 하는 목적. 결과적으로 P4 는 embedded browser 없이 최신 웹 앱을 그대로 표시한다.

### 8.2 엔드포인트 · 튜닝

- `GET /frame.jpg` — 최신 JPEG (P4 가 700 ms 주기로 폴링)
- `GET /health`, `GET /stats` — uptime · 프레임 카운터 · 에러율
- 튜닝 파라미터: `VIEW_W×VIEW_H=800×1280` (P4 패널 정확 일치), `JPEG_QUALITY=60`, `INTERVAL_MS=700`

이 문서에서는 실 subdomain 을 `<service-host>` 로만 표기한다 (익명화 정책상 실 도메인 미노출).

### 8.3 CAM MJPEG 프록시와의 관계

Backend (`legacy/server/backend/src/routes/stream.ts`) 에는 별개로 MJPEG 프록시 엔드포인트가 있다:

```
GET /api/stream/proxy/mjpeg/{streamId}?token={proxyToken}
```

이 프록시는 HTTPS 사이트에서 HTTP MJPEG (CAM 직접 URL) 을 `<img>` 태그로 표시할 때 발생하는 Mixed Content 를 우회하기 위한 것으로, remote-webview 서비스가 이 프록시 URL 을 다시 캡처하는 형태로 CAM 스트림도 P4 원격 뷰에 통과시킨다.

---

## 9. 데이터 흐름 다이어그램

### 9.1 정상 텔레메트리 흐름

```
┌─────────┐  ①      ┌─────────┐  ②     ┌──────────┐  ③        ┌─────────┐
│ SHT20   │───I2C──►│  Nano   │──UART─►│    P4    │──MQTT────►│ mosquitto│
│ TSL2591 │  read   │ 328P    │ 0xA5.. │  ESP32P4 │ tele/5s   │ broker   │
│ MH-Z19B │         └────┬────┘  0x5A  └────┬─────┘           └────┬────┘
└─────────┘              │                  │                       │
                         │ ④GPIO            │ status                │ ⑤sub
                         ▼                  │ (dirty push)          │
                   ┌───────────┐            │                       ▼
                   │  Relays   │            │                ┌─────────────┐
                   │  x5       │            │                │  backend    │
                   └───────────┘            │                │  Node API   │
                                            │                │  + Postgres │
                                            │                └──────┬──────┘
                                            │                       │ ⑥WS
                                            │◄──cmd (relay set)─────┤
                                            │                       ▼
                                            │                ┌─────────────┐
                                            └──cfg-latest───►│  React SPA  │
                                              (schedule,     │  (browser)  │
                                               waterPumpCycle,└─────────────┘
                                               alarmRules,
                                               aiPreset)

① Nano I2C read (10s 주기)
② UART frame publish (센서 5s, state 2s)
③ MQTT tele publish (5s)
④ Nano 자동제어 or P4 command 응답
⑤ Backend 가 MQTT sub → DB insert → WS fanout
⑥ SPA 조작 → backend → MQTT cmd → P4 → UART → Nano → 릴레이
```

### 9.2 CAM 스트림 흐름 (사용자 로컬 시청)

```
┌────────────┐  MJPEG :81   ┌──────────┐  MJPEG frames   ┌──────────┐
│ ESP32-CAM  │─────────────►│  LAN     │────────────────►│  User    │
│  OV2640    │              │ (Wi-Fi)  │                 │  Phone   │
└──────┬─────┘              └──────────┘                 │  Browser │
       │                                                 └──────────┘
       │ (IP/MAC over SoftSerial)
       ▼
┌────────────┐  ①IP/MAC     ┌──────────┐  hello.cam_ip   ┌──────────┐
│  Nano      │──cache/relay►│    P4    │────────────────►│ backend  │
│ (SoftSer)  │              │          │                 │          │
└────────────┘              └────┬─────┘                 └────┬─────┘
                                 │                            │
                                 │ Camera tab                 │ SPA cam URL
                                 ▼ (LVGL MJPEG frame render)  ▼
                          ┌────────────┐                ┌──────────┐
                          │ P4 LCD     │                │  User    │
                          │ 800×1280   │                │ Browser  │
                          └────────────┘                │  <img>   │
                                                        └──────────┘
```

### 9.3 원격 P4 미러링 흐름 (§8)

```
┌──────────┐  Puppeteer     ┌───────────────┐  GET /frame.jpg   ┌──────┐
│ webview  │◄─────render────┤ <service-host>│                   │  P4  │
│ service  │  (headless)    │  React SPA    │◄──────poll────────┤ LCD  │
│ :8080    │                └───────────────┘  (700ms 주기)     └──────┘
└──────────┘
```

---

## 10. KS X 3267 표준 스택 (SerialLink) 과의 관계

이 냉장고팜 (KITV3) 프로젝트와 **SerialLink KS X 3267 스택** 은 이름·소유주만 공유할 뿐 완전히 별개의 서사·저장소·프로토콜을 가진다.

| 축 | 냉장고팜 (본 저장소) | SerialLink KS X 3267 (별도) |
|---|---|---|
| 목표 | 완제품 (냉장고 형태 스마트팜 1대) | 표준 준수 이기종 상호운용 platform |
| Tier 구조 | Nano ↔ P4 ↔ CAM (3 MCU, 자체 링크) | Master(S3) ↔ Slave(C3) 여러 대 (RS485 다중) |
| 통신 프로토콜 | 자체 binary UART (0xA5/0x5A) | Modbus RTU (KS X 3267 §4.1), 9600 bps |
| Backend | Node Express + Vite SPA (legacy) | Rust axum + SvelteKit + TimescaleDB (new) |
| DB | Postgres JSONB | Postgres + TimescaleDB hypertable |
| 저장소 | 이 저장소 (public showcase) | [seriallink-showcase](https://github.com/yeyebee/seriallink-showcase) |

**왜 자체 프로토콜 vs 표준을 나눴는가**:

- 냉장고팜은 완제품 내부 링크 — 상대가 오직 하나, 표준 오버헤드가 순전히 낭비
- SerialLink KS X 는 여러 제조사 slave 가 하나의 bus 에 붙는 시나리오 — 표준 준수가 목적 자체
- 둘 다 유지되는 이유는 각각 다른 시장·다른 요구를 커버하기 때문

두 프로젝트는 **backend 도 별개**다. 냉장고팜은 legacy Node + Postgres 만 사용하고, 새 Rust + Timescale 스택과는 접점이 없다.

> **이후 정정 (2026-12):** 위 서술은 KITV3 기준이다. 다음 세대인 v5 개발기는 새 Rust 서버에 붙는다 — [v5 구조](v5-architecture.md).
> 두 서버가 한 호스트에서 공존하는 방식은 [SerialLink 쇼케이스의 서버 이전 문서](https://github.com/yeyebee/seriallink-showcase/blob/main/docs/server-migration.md)에 있다.

Crosslink: [SerialLink KS X 3267 showcase](https://github.com/yeyebee/seriallink-showcase)

---

## 부록: 파일 인덱스

이 아키텍처를 코드로 확인할 때 참고할 위치.

| 관심 주제 | 파일 |
|---|---|
| Nano UART protocol 정의 | `firmware/nano/nano_config.h`, `nano_uart_protocol.{h,cpp}` |
| Nano 메인 loop | `firmware/nano/nano.ino` |
| Nano 자동제어 | `firmware/nano/auto_controller.cpp` |
| Nano 센서 매니저 (5중 방어망 1·2차) | `firmware/nano/sensor_manager.cpp` |
| P4 UART parser + reconciliation | `firmware/p4/main/link_uart.c` |
| P4 MQTT backend | `firmware/p4/main/link_backend.c` |
| P4 CAM link | `firmware/p4/main/link_cam.c` |
| P4 Wi-Fi | `firmware/p4/main/link_wifi.c` |
| P4 LVGL UI | `firmware/p4/main/ui_app.c` |
| P4 display stack init | `firmware/p4/main/display_stack.c` |
| JD9365 vendor driver | `firmware/p4/main/esp_lcd_jd9365.c` |
| GSL3680 터치 driver | `firmware/p4/main/esp_lcd_gsl3680.c` |
| CAM main | `firmware/esp32-cam/main/main.c` |
| CAM MJPEG server | `firmware/esp32-cam/main/cam_stream.c` |
| Remote webview 서비스 | `webview/server.js` |

관련 문서:
- [blog-post.md](../blog-post.md) — 개발 여정, 사고 및 수리 서사
- [incidents.md](./incidents.md) — 상세 사고 리포트 (18h freeze 등)
- [firmware/README.md](../firmware/README.md) — 빌드/플래시 절차
