---
title: "냉장고팜 — 냉장고 형태 스마트팜 완제품 개발기와 사고 대응 다층 방어망"
description: "P4 + Arduino Nano + ESP32-CAM 조합의 완제품 스마트팜. 18h freeze 사고와 32°C 폭주를 겪으며 5중 방어망을 구축한 이야기."
pubDate: 2026-07-24
tags: ["smart-farm", "esp32", "arduino", "lvgl", "product-story", "incident-response", "watchdog"]
draft: false
---

# 냉장고팜 — 냉장고 형태 스마트팜 완제품 개발기

> 미니 냉장고 케이스 안에 식물 챔버, 릴레이 5종, LVGL 터치 UI, 카메라 스트림, MQTT backend 연동까지
> 밀어넣은 완제품 스마트팜의 이야기. 그리고 그것이 18 시간 얼어붙었을 때 어떻게 다시는 얼지 않게 만들었는지에 대한 이야기.

---

## 목차

1. [들어가며 — 왜 냉장고 형태인가](#1-들어가며--왜-냉장고-형태인가)
2. [시스템 구성 — 3-tier hardware](#2-시스템-구성--3-tier-hardware)
3. [왜 Nano 를 뒀나 — 실시간 릴레이 안정성](#3-왜-nano-를-뒀나--실시간-릴레이-안정성)
4. [P4 + LVGL — 800×1280 터치 UI](#4-p4--lvgl--8001280-터치-ui)
5. [ESP32-CAM MJPEG 스트림](#5-esp32-cam-mjpeg-스트림)
6. [자체 UART 프로토콜 — 0xA5 / 0x5A](#6-자체-uart-프로토콜--0xa5--0x5a)
7. [판매 채널 준비 — 인증·packaging·원격 지원](#7-판매-채널-준비--인증packaging원격-지원)
8. [첫 사고 — D-23A08CD8 18h freeze (2026-05-17)](#8-첫-사고--d-23a08cd8-18h-freeze-2026-05-17)
9. [다층 방어망 완성](#9-다층-방어망-완성)
10. [두번째 사고 — 2026-06-02 2h18m 네트워크 단절 + 32°C 폭주](#10-두번째-사고--2026-06-02-2h18m-네트워크-단절--32c-폭주)
11. [원격 지원 — remote-webview](#11-원격-지원--remote-webview)
12. [legacy → NEW 마이그레이션 — 왜 KS X 3267 로 갔나](#12-legacy--new-마이그레이션--왜-ks-x-3267-로-갔나)
13. [얻은 것](#13-얻은-것)
14. [정리와 남은 일](#14-정리와-남은-일)

---

## 1. 들어가며 — 왜 냉장고 형태인가

"스마트팜" 이라는 단어를 검색해 보면 대부분 유리온실 아니면 대규모 컨테이너 팜 사진이 나온다.
투자 기사에서는 수억, 수십억 단위 CAPEX 가 붙는다.

그런데 실제 시장에는 훨씬 조용한 세그먼트가 하나 더 있다 — **가정용·소상공인용·교육용 소형 완제품 스마트팜**.
"셀러드 팜", "허브 팜" 같은 이름으로 팔리는 크기, 대략 **미니 냉장고 한 대 정도의 부피**.

우리가 만든 제품은 이 세그먼트에 속한다. 이름은 **냉장고팜**.
말 그대로 미니 냉장고 케이스를 그대로 활용해 안에 식물 챔버를 넣고, 온·습도·조도·CO₂ 를 감시하고,
FAN / HEATER / COOLING / LED / WATER 5종의 릴레이로 환경을 제어한다.

### 왜 굳이 "냉장고" 케이스인가

이건 그냥 "귀엽다" 는 이유가 아니다. 냉장고 케이스를 활용할 때 얻는 실무적 이점이 꽤 크다.

1. **단열이 이미 되어 있다.**
   냉장고 케이스는 폴리우레탄 폼 단열재가 벽에 채워져 있다.
   외부 온도 변동을 챔버 내부로부터 격리해 주는 효과가 그대로 재활용된다.
   유리온실 대비 히터·냉각기 사용 duty 가 훨씬 낮다.

2. **밀폐가 이미 되어 있다.**
   문짝 가스켓(자석 실링) 이 이미 붙어 있어 습도/CO₂ 를 챔버 안에 가둘 수 있다.
   식물이 광합성으로 CO₂ 를 소비하는 상태를 실측할 수 있는 최소한의 격리가 된다.

3. **조명 제어가 쉽다.**
   케이스 자체가 불투명이라 외부 광 노이즈가 없다.
   내부 LED 만 켜 두면 그것이 곧 조도 100%. 조도 센서 값이 오차 없이 LED PWM 에 정확히 매핑된다.

4. **판매 채널이 이미 있다.**
   미니 냉장고는 온라인 종합몰에서 흔한 SKU 다.
   유통 채널 실무자에게 "가로/세로/깊이 몇 cm 짜리 박스" 라고 설명하기가 매우 쉽다.
   포장/배송/설치 표준이 이미 정해져 있는 폼팩터를 재활용하는 것.

이 네 가지 이유가 겹쳐서 우리는 "우선 냉장고팜 부터 만들자" 로 결정했다.
KS X 3267 같은 국가 표준 스마트팜 스택은 **그 이후에** 별도 프로젝트로 파생됐다 (§12 참고).

---

## 2. 시스템 구성 — 3-tier hardware

냉장고팜 한 대에는 서로 다른 세 개의 MCU 가 들어간다.
각자 다른 언어(C, C++, Arduino sketch), 다른 SDK(ESP-IDF, Arduino, ESP-IDF),
다른 통신 매체(UART, Wi-Fi, HTTP MJPEG) 로 얽혀 있다.

```
[SHT20 + TSL2591 + MH-Z19B (I2C / PWM)]
            │
            ▼
    ┌───────────────────────┐
    │ Arduino Nano          │   릴레이 실시간 제어
    │  ATmega328P @ 16MHz   │   센서 read (I2C + PWM)
    │  32KB Flash / 2KB SRAM│   자동제어 최소 로직
    └───────────────────────┘
      ├── UART (115200 8N1) ───────────┐
      └── GPIO ──▶ 릴레이 5종           │
                    (FAN / HEATER /     │
                     COOLING / LED /    │
                     WATER)             │
                                        ▼
    ┌───────────────────────────────────────┐
    │ JC-ESP32P4-M3                         │   LVGL UI (800×1280)
    │  ESP32-P4 @ 400MHz, Xtensa LX7        │   MIPI DSI + capacitive touch
    │  16MB PSRAM / 16MB Flash              │   Wi-Fi (모듈 코프로세서 경유)
    │  JD9365 LCD + GSL3680 touch           │   MQTT + REST 링크
    └───────────────────────────────────────┘
              │
              ▼
    Wi-Fi ──▶ MQTT broker ──▶ backend (Node/Express + Postgres)
              │
              │  webview 로 MJPEG 표시
              ▼
    ┌───────────────────────┐
    │ ESP32-CAM             │   OV2640 카메라 + Wi-Fi
    │  ESP32-D0WD @ 240MHz  │   자체 HTTP 서버
    │  4MB PSRAM            │   MJPEG streaming
    └───────────────────────┘
```

세 MCU 가 각자 다른 역할을 맡는 이유는 **책임 분리** 다.

| 계층 | MCU | SDK | 언어 | 담당 |
|---|---|---|---|---|
| 물리 제어 | Arduino Nano (ATmega328P) | Arduino | C++ | I2C 센서 read, 5종 릴레이, 실시간 자동제어 최소 로직 |
| UX / 통신 | JC-ESP32P4-M3 | ESP-IDF | C | LVGL 800×1280 터치 UI, Wi-Fi, MQTT publish, backend 명령 수신 |
| 영상 | ESP32-CAM | ESP-IDF (Arduino 에서 마이그레이션) | C | OV2640 캡처, HTTP MJPEG 스트리밍 |

핵심은 이거다: **P4 가 죽어도 Nano 는 산다.**
P4 가 Wi-Fi 스택 문제로 멈춰도, Nano 는 여전히 SHT20 을 읽고 있고 자동제어 조건에 따라 팬을 돌린다.
반대로 Nano 가 죽어도, P4 는 여전히 UI 를 표시하고 사용자 터치는 받는다 (다만 실제 릴레이 반응은 없다).
이 이중화가 다층 방어망의 물리적 근거가 된다.

---

## 3. 왜 Nano 를 뒀나 — 실시간 릴레이 안정성

솔직히 처음에는 "P4 하나로 다 하자" 는 유혹이 있었다.
ESP32-P4 는 400MHz 듀얼 코어에 16MB PSRAM 을 붙일 수 있고, Wi-Fi 도 (외부 모듈 경유긴 하지만) 붙는다.
GPIO 도 충분하다. 릴레이 5개, I2C 센서, PWM 카운터, 다 P4 하나로 붙일 수 있다.

그런데 결과적으로 우리는 **Arduino Nano ATmega328P — 2010 년대 초반의 8-bit MCU** 를 굳이 병용했다.
왜?

### 이유 1 — RTOS 스케줄러가 없는 단순함

Arduino Nano 는 `setup() → loop()` 무한 루프 딱 하나만 돈다.
RTOS 태스크가 없고, 세마포어가 없고, 우선순위 인버전이 없고, 힙 단편화가 없다.

릴레이 5종을 켜고 끄는 로직은 **본질적으로 단순한 상태 머신** 이다.
"온도가 26°C 초과면 팬 ON, 22°C 미만이면 팬 OFF (히스테리시스)" 같은 규칙.
이 정도 로직은 RTOS 스케줄러 안에 넣으면 오히려 잠재 버그 표면적만 커진다.

Nano 는 `loop()` 한 사이클을 100ms 안에 끝내고, 그 사이 릴레이 상태가 바뀌면 즉시 GPIO 가 반응한다.
지연이 예측 가능하다. RTOS 에서 task 우선순위가 밀리거나 mutex 를 기다리는 상황이 원천적으로 없다.

### 이유 2 — P4 crash 로부터 완전한 격리

P4 가 out-of-memory 로 죽거나, LVGL task 가 무한 루프에 빠지거나, Wi-Fi 드라이버가 hang 하거나 하는 상황이
현실에서 종종 일어난다 (뒤에 사고 사례로 나온다).
이 순간에도 냉장고팜 안의 히터가 계속 켜져 있으면 **화재 위험** 이다.

Nano 는 P4 와 UART 로만 연결되어 있다. 전원도 완전 별도(각자 자기 5V 를 받는다).
P4 가 뻗어도 Nano 는 그것을 알 필요조차 없다 — 그저 "UART 로 들어오는 명령이 없어졌군" 정도로 인식하고,
자기 자동제어 로직에 따라 팬/히터를 계속 제어한다.

Nano 의 자동제어는 의도적으로 최소한 (팬 on/off 만) 만 담당한다.
`legacy/kit-v3/p4/nano_uart_echo/nano/auto_controller.cpp` 발췌:

```cpp
// === Temperature-based Fan Control ===
if (sensor.temperature >= AUTO_TEMP_THRESHOLD) actuators->setFan(true);
else                                            actuators->setFan(false);
```

세 줄. 상수 하나. 이 정도만 있어도 "P4 가 죽었을 때 최소한 냉기 순환은 유지된다".
Cooling 릴레이 (컴프레서 급 액추에이터) 는 backend rule 에 의해서만 발화하도록 남겼다 —
Nano 가 시야가 좁아서 임의로 컴프레서를 켜기 시작하면 오히려 사고 확률이 커지기 때문이다.
이 결정이 나중에 **두번째 사고의 원인** 이 된다 (§10 참고).

### 이유 3 — I2C 센서 스택의 라이브러리 성숙도

SHT20, TSL2591, MH-Z19B 는 다 Arduino 생태계에서 수십만 번 검증된 라이브러리가 있다.

- `SHT2x by Rob Tillaart` — 온·습도
- `Adafruit TSL2591` — 조도
- MH-Z19B — 라이브러리 없이 `pulseIn()` PWM 폴링

ESP-IDF 로 이걸 다시 짜려면 각 센서 데이터시트 다시 읽고, I2C driver 세팅하고,
잘못 붙였을 때 hang 하는 케이스(NACK, clock stretching) 하나하나 다시 검증해야 한다.
Nano + Arduino 로 붙이면 30분 안에 log 를 볼 수 있다.

프로덕트 개발에서 "이 부품에 시간을 얼마나 쓸 것인가" 는 항상 선택이다.
센서 스택은 우리가 발명할 부분이 아니라 이미 다른 사람들이 잘 만든 것을 얹어야 하는 부분이었다.

---

## 4. P4 + LVGL — 800×1280 터치 UI

물리 제어를 Nano 에 맡긴 대신, 사용자와 만나는 모든 것은 P4 가 담당한다.

### 4.1 하드웨어 — JD9365 + GSL3680

JC-ESP32P4-M3 개발 보드는 8" MIPI DSI 패널을 지원한다.
우리가 쓴 것은 **JD9365** 드라이버 IC 가 붙은 800×1280 IPS 패널 + **GSL3680** capacitive touch controller.

MIPI DSI 는 ESP32-P4 의 강점 중 하나다. LCD 표시 대역폭이 크고, LVGL 의 partial refresh 로도 60fps 가 나온다.
QSPI 로 붙이는 소형 원형 LCD 대비 훨씬 넓은 캔버스를 얻는다 — 이 폼팩터가 곧 냉장고 문짝 안쪽에 붙는 UI 로 그대로 이어졌다.

관련 드라이버 소스는 `p4/main/esp_lcd_jd9365.c` 와 `esp_lcd_gsl3680.c` 에 있다.
GSL3680 은 초기화 시퀀스에 특유의 firmware upload 가 필요한데, 이 부분은 `gsl_point_id.c` 에 벤더 제공 blob 을 그대로 반영했다.

### 4.2 LVGL — Flex layout 로 카드 배치

UI 구조는 LVGL 의 flex layout 으로 구성한다.
메인 화면 상단에는 온도 / 습도 / 조도 / CO₂ 4개의 sensor card 가 flex row 로 놓이고,
하단에는 릴레이 5종의 토글 버튼 + 자동제어 on/off + WiFi 상태 버튼이 flex row 로 놓인다.

카드 자체는 `lv_obj_t *` 컨테이너에 `lv_label_t *` 값 라벨을 두 개 (`title`, `value`) 넣은 단순한 구조.
Nano 로부터 UART 로 새 센서값이 들어오면 `link_uart.c` 가 event 를 UI queue 에 밀어넣고,
UI task 가 `lv_label_set_text_fmt(...)` 로 라벨을 갱신한다.

### 4.3 Backend 링크 — Wi-Fi + MQTT + REST

P4 는 세 방향으로 backend 와 통신한다.

- **MQTT publish (up)** — 5초마다 최신 센서값을 `iot/sensor/D-23A08CD8` 같은 토픽에 JSON 으로 publish
- **MQTT subscribe (down)** — backend 의 자동제어 evaluator 가 판단한 `gpio_cmd` (릴레이 on/off) 를 수신
- **REST (occasional)** — OTA 업데이트 확인, WiFi credential 서버 등록

MQTT 명령이 오면 `link_backend.c` 가 그것을 UART 명령 (예: `CMD_COOLING_ON = 0x0D`) 으로 변환해 Nano 에 보낸다.
Nano 는 그것을 받아 GPIO 를 조작한다.

여기서 **backend 이 실제로 자동제어의 두뇌** 라는 점이 중요하다.
Nano 는 최소한 (팬) 만 자체 판단하고, 나머지 결정 (히터/냉각/조명/급수) 은 전부 backend rule engine 이 내린다.
이 설계가 나중에 사고를 키운 원인이 되기도 한다 (§10).

### 4.4 Webview 컴포넌트

메인 화면 우측 상단에는 카메라 뷰가 있다.
이것은 별도의 브라우저 렌더러 (chromium 등) 를 얹은 것이 아니라,
**LVGL canvas 위에 MJPEG frame 을 직접 decode 해서 blit** 하는 자체 컴포넌트다.

ESP32-CAM 이 `/stream` 엔드포인트로 multipart/x-mixed-replace 형식의 MJPEG 을 뱉는다.
P4 는 그 HTTP 스트림을 chunk 단위로 파싱해 JPEG boundary 를 찾고, 한 프레임씩 `esp_jpeg_decode()` 로 RGB565 로 풀어서 LVGL canvas 에 밀어넣는다.
프레임 rate 는 3~5fps 정도로 낮지만, 냉장고 안 식물 상태를 확인하는 용도로는 충분하다.

---

## 5. ESP32-CAM MJPEG 스트림

ESP32-CAM 은 OV2640 카메라 모듈이 붙은 저가 dev board 다.
Arduino 예제로 유명한 `CameraWebServer` 스케치를 다들 한 번쯤 굽는데,
그것을 우리는 **ESP-IDF 로 마이그레이션** 해서 냉장고팜에 편입시켰다.

Arduino 에서 IDF 로 옮긴 이유:

1. **동일 SDK 통일** — 나머지 P4 도 IDF 라서 빌드/디버깅 도구가 통일된다
2. **Wi-Fi 재연결 정책** — IDF 의 `esp_wifi_*` API 로 직접 이벤트 후킹하면 backoff / retry 정책이 명확해진다
3. **MJPEG 버퍼 관리** — Arduino `esp_camera_fb_get()` 는 그대로 쓰되, HTTP 응답 파이프라인을 `esp_http_server` 로 대체해 stack 사용량을 줄임

CAM 은 자체 IP 를 DHCP 로 받고, 그 IP 를 별도 UART (SoftwareSerial) 로 Nano 에 알린다.
Nano 는 그것을 UART 프로토콜의 특수 프레임 (`0xA5 0xFF ip[4] 0x5A`) 으로 P4 에 재중계한다.
P4 는 그 IP 를 알고 있어야 webview 가 정확한 주소로 `/stream` 을 요청할 수 있다.

```
[OV2640] ──▶ ESP32-CAM ──DHCP──▶ 공유기
                │
                ├── HTTP MJPEG server (/stream)
                └── UART (baud 115200) ──▶ Nano ──UART──▶ P4
                    (IP/MAC 주기적 브로드캐스트)
```

이 IP 브로드캐스트 트릭은 냉장고팜 특유의 상황을 해결한다:
사용자가 냉장고 자체를 다른 방으로 옮기고 다른 Wi-Fi 에 연결하면 CAM 도 새 IP 를 받는데,
P4 가 그것을 자동으로 감지해서 webview 가 곧바로 새 IP 로 붙는다.
mDNS 로 처리할 수도 있지만, 냉장고팜 배포 환경 (가정용 공유기) 에서는 mDNS 가 안 되는 케이스가 많아 UART 경유가 확실하다.

---

## 6. 자체 UART 프로토콜 — 0xA5 / 0x5A

Nano ↔ P4 사이는 표준 프로토콜 (Modbus 등) 을 쓰지 않는다.
완제품 내부 통신이라 **자체 프로토콜** 을 정의했다.

### 6.1 프레임 구조

가장 단순한 형태:

```
┌──────┬──────┬─────────────┬──────┐
│ 0xA5 │ CMD  │ PAYLOAD ... │ 0x5A │
└──────┴──────┴─────────────┴──────┘
  header  1B    N bytes       footer
```

- **header** `0xA5`, **footer** `0x5A` — 프레임 경계 마커
- **CMD** 1 바이트 — 명령 종류
- **PAYLOAD** — CMD 에 따라 길이 결정 (1 ~ 6 바이트)

Checksum / CRC 는 **일부러 넣지 않았다**.
이유: UART 는 board-to-board 30cm 직결이고, baud 는 115200 로 충분히 안정적이다.
CRC 를 넣으면 Nano side 계산 부하가 생기고, 128B SRAM 만 있는 Nano 에서는 무시할 수 없다.
그 대신 P4 측에서 payload 값 자체를 sanity check 한다 (예: humidity 0-100 범위 밖이면 discard).

### 6.2 명령 카탈로그 — 예시

| CMD | 방향 | 의미 | 길이 |
|---|---|---|---|
| `0x01` | Nano → P4 | 전체 센서 (온·습·조·CO₂) 한번에 | 9B |
| `0x10` | Nano → P4 | 온도만 | 4B |
| `0x11` | Nano → P4 | 습도만 | 4B |
| `0x12` | Nano → P4 | 조도만 | 5B |
| `0x13` | Nano → P4 | CO₂ 만 | 5B |
| `0x02` | Nano → P4 | 릴레이 상태 6종 | 9B |
| `0xFF` | Nano → P4 | CAM IP | 7B |
| `0x03` | P4 → Nano | FAN ON | 3B |
| `0x04` | P4 → Nano | FAN OFF | 3B |
| `0x07/0x08` | P4 → Nano | AUTO 모드 ON/OFF | 3B |
| `0x09/0x0A` | P4 → Nano | HEATER ON/OFF | 3B |
| `0x0B/0x0C` | P4 → Nano | LED ON/OFF | 3B |
| `0x0D/0x0E` | P4 → Nano | COOLING ON/OFF | 3B |

전송·수신 코드는 `nano_uart_protocol.cpp` 와 `p4/main/link_uart.c` 양쪽에 대칭으로 구현.

### 6.3 인코딩 함정 — 음수 온도

가장 오래 걸린 버그 하나는 **음수 온도** 였다.

초기 구현은 이랬다:

```cpp
packet[2] = (uint8_t)data.temperature;
```

문제는 `data.temperature` 가 float 이고, 예를 들어 -1.0f 일 때 `(uint8_t)-1.0f` 은 처리계 정의라는 것.
gcc-avr 에서는 undefined behavior 로 `0` 이나 `255` 가 나올 수 있고,
컴파일러 최적화 옵션에 따라 값이 달라졌다.

수정본 (`nano_uart_protocol.cpp:123-127`):

```cpp
/* 온도는 부호 있는 1바이트로 송신. float → uint8_t 직접 캐스팅 시 음수값이
   0xFF 대역으로 wrap-around 되어 P4 가 255°C 로 해석하는 버그가 있었다.
   int8_t 경유로 비트패턴 보존: -1°C → 0xFF, -2°C → 0xFE. P4 측에서
   (int8_t)pkt[2] 로 디코드. 범위 [-128, +127] — SHT20(-40~+125°C) 충분. */
int8_t t8 = (int8_t)data.temperature;
if (data.temperature < -128.0f) t8 = -128;
else if (data.temperature > 127.0f) t8 = 127;
packet[2] = (uint8_t)t8;
```

P4 측도 대응 (`p4/main/link_uart.c:95`):

```c
/* 온도는 Nano 가 int8_t 비트패턴으로 송신 — 음수 보존을 위해 signed 디코드.
   이전에는 (float)pkt[2] (unsigned) 로 읽어 -1°C 가 255°C 로 찍혔다. */
s_temp = (float)(int8_t)pkt[2];
```

이 버그는 냉장고팜 첫 사고 (§8) 의 사후 로그 분석에서 발견됐다 —
사고 복구 후 첫 재부팅에서 t=-1°C 가 찍혔는데, 그것이 실제로는 0°C 근처의 결빙 상태였고
DHT11 처럼 underflow 를 -1 로 표시하는 특성으로 확인됐다.
signed 디코드로 수정한 뒤로는 겨울철 배포에서도 온도 라인이 깨끗해졌다.

### 6.4 왜 표준을 안 썼나

이 시점에 자연스러운 질문이 나온다: **왜 Modbus 나 CANopen 을 안 썼나?**

정답: 그 표준들이 이 시나리오에 필요한 게 아니었다.

- Modbus RTU 는 RS485 multidrop 을 전제로 하고, address 관리가 있다. 냉장고팜은 board-to-board 1:1 이라 address 개념이 무의미하다.
- CANopen 은 노드 count 확장에 강하지만 CAN 트랜시버 하드웨어가 필요하다. 8-bit Nano 에 CAN 을 붙이는 것은 오버킬.
- 두 표준 다 그 상호운용성이 없는 상황 (완제품 내부) 에서는 오버헤드만 남는다.

반면 **다른 벤더 노드와의 상호운용성이 필요한 상황** (센서 모듈을 여러 제조사에서 사올 수 있는 상황) 에서는 표준이 반드시 필요하다.
이 판단이 나중에 KS X 3267 스택 파생 프로젝트를 낳는다 (§12).

---

## 7. 판매 채널 준비 — 인증·packaging·원격 지원

여기까지가 "만드는" 이야기였다. 여기서부터는 **"판매하는" 이야기** 다.
개인 프로젝트와 완제품 사이의 가장 큰 gap 은 대개 이 지점이다.

### 7.1 인증 — KC 마크

한국에서 소비자 전자제품을 정식 유통하려면 KC 인증이 필요하다.
냉장고팜의 경우 크게 두 항목이 걸린다.

- **KC 안전** — 220V 전원부, 릴레이 접점, 내부 배선 절연
- **KC EMC** — 방사·전도 노이즈 (Wi-Fi + LCD + MCU 3 종이 한 케이스 안에 있어서 원래도 예민한 구조)

시제품 단계에서 이미 EMC pre-scan 을 돌려 스펙트럼 형태를 확인했다.
특히 P4 의 MIPI DSI 클럭이 근처 대역에 spur 를 뿌려서, 별도 페라이트 비드 + PCB 접지면 강화로 완화했다.

### 7.2 Packaging

미니 냉장고 케이스를 활용하는 것의 장점 중 하나가 여기서 나온다:
**포장 박스가 이미 표준화되어 있다**.
가로/세로/높이 스펙만 맞추면 물류사가 그대로 처리한다.

내부에는:
- 냉장고팜 본체 (전원 케이블 부착)
- 사용자 매뉴얼 (초기 Wi-Fi 설정 QR 포함)
- 씨앗 스타터 팩 (상추, 바질 등)
- 급수 튜브 + 저수 탱크
- LED bar (12V 별도)

첫 배송분은 손으로 조립·검수해서 나갔다.
매 배송 전 최소한 24시간 idle 통전을 거쳐 immediate infant mortality 를 걸러낸다.

### 7.3 원격 지원 — remote-webview

가정용 완제품에서 가장 무거운 비용 요소는 **CS (고객지원)** 다.
"불이 안 들어와요", "물이 안 나와요", "화면이 이상해요" — 이걸 매번 방문 지원하면 마진이 다 날아간다.

우리는 P4 UI 를 **원격에서 그대로 볼 수 있는 remote-webview** 를 만들었다.
동작 원리:

```
[사용자 P4] ──WebSocket──▶ [backend proxy] ──WebSocket──▶ [지원 담당자 브라우저]
     │                          │
     └── LVGL screen capture    └── 별도 subdomain 로 서빙
        (JPEG, 2~3 fps)
```

원격 담당자는 브라우저에서 사용자의 실제 P4 화면을 실시간으로 본다.
필요하면 클릭 이벤트도 프록시로 되돌려서, 지원 담당자가 원격에서 UI 를 직접 조작할 수도 있다.

MJPEG proxy 는 그대로 통과되므로 카메라 뷰까지 원격에서 볼 수 있다.
"식물이 실제로 잘 자라고 있는지" 를 원격 지원 담당자가 눈으로 확인할 수 있는 것이다.

이 원격 지원 인프라가 사고 대응 (§8, §10) 에서도 결정적 역할을 한다 —
사고 발생 시 지원 담당자는 물리 현장에 가지 않고 백엔드 로그와 remote-webview 로 상태를 확인한 뒤,
필요한 경우 원격 리부팅 명령을 걸 수 있다.

---

## 8. 첫 사고 — D-23A08CD8 18h freeze (2026-05-17)

여기까지 왔으면 "제품이 잘 굴러가고 있다" 는 이야기다.
실제로 초기 배포분은 몇 주간 잔잔히 돌았다. 그러다 2026 년 5 월 17 일, 냉장고팜 한 대에서 이상이 감지됐다.

### 8.1 증상

- **디바이스**: D-23A08CD8 (KITV3, 사용자 배포분)
- **기간**: 2026-05-17 16:06:36 ~ 2026-05-18 10:14:32 (**18시간 7분 55초**)
- **관측**: 냉장고팜 내부에 넣어둔 물이 **얼음** 이 됐다
- **화면 표시**: 24°C, 습도 100%
- **실제 환경**: 0°C 이하 (물 결빙 = 팩트)

즉 UI 는 24°C 라고 잘 표시하고 있는데 실제 챔버 안은 얼어붙어 있었다.
자동제어가 "26°C 이상이면 cooling ON, 22°C 미만이면 cooling OFF" 규칙으로 돌고 있었기 때문에,
센서가 계속 24°C 를 뱉고 있는 이상 시스템은 "아직 냉각을 껐다가 다시 켜야 할 시점" 이라고 판단하고 있었다.
그런데 정작 실제 챔버는 이미 얼어붙었다.

### 8.2 DB 로 재구성한 사고 시퀀스

Backend 는 5초마다 sensor_data 를 저장하고 있었다.
Postgres 에서 SQL 로 다시 확인해 보니 명백한 패턴이 보였다.

| 시각 (KST) | 이벤트 | 출처 |
|---|---|---|
| 16:06:31 | 마지막 정상 sensor 변동 (t=23, h=100, co2=544) | sensor_data |
| **16:06:36.906** | **모든 값이 한 단계도 변하지 않기 시작** | sensor_data |
| 16:06:38.394 | GPIO 5 (냉각) = true (규칙에 따른 정상 평가) | gpio_status_history |
| 16:06 – 10:14 | 5초 간격 publish 정상. **하지만 payload 가 모두 identical** (12,989 row) | sensor_data |
| 18:00, 21:00, 09:00 | 다른 GPIO (FAN 등) 는 정상 6분 duty 로 토글 | gpio_status_history |
| 10:13:54 | GPIO 5 = false (수동 OFF) | gpio_status_history |
| 10:15:23 | 51초 갭 후 첫 리부팅, t=-1°C 기록 (실측 0°C 이하 방증) | sensor_data |
| 10:16:48 | 두번째 리부팅 | sensor_data |
| 10:17:22 | 자동제어 첫 정상 발화 (히터 ON) | auto_control_history |

핵심 관찰: **payload 는 매 5초마다 정확히 도착하고 있었지만, 값이 12,989 번 연속으로 동일했다.**
publish 파이프라인 자체는 살아있었고, MQTT/WiFi 도 살아있었다. 죽은 것은 **sensor read 그 자체** 였다.

### 8.3 Root cause — Nano SHT20 stuck

Nano 의 `SensorManager::update()` 가 `sht.read()` 를 호출하는데,
어떤 이유로 이 함수가 **실패 리턴만 하거나, 성공은 리턴하지만 계속 같은 값** 을 뱉기 시작했다.

- SHT2x 라이브러리의 `read()` 는 Wire 트랜잭션 실패 시 마지막 read 를 그대로 두고 false 를 리턴한다
- 우리 코드는 그 실패를 감지하고 "이전 값 유지" 로 폴백한다
- 결과: 온도 = 24°C, 습도 = 100% 가 마지막으로 성공한 값 그대로 무한히 고착

Wire 라이브러리 (AVR I2C 드라이버) 자체가 특정 상태에서 **버스를 놓지 못하고 hang** 하는 알려진 케이스가 있다:
slave 가 clock stretching 도중 사망하거나, ESD 로 SDA/SCL 이 튀거나, 라인이 전기적으로 noise 를 먹으면
Wire 의 `twi_readFrom()` 이 `TWIE` interrupt 를 무한히 기다린다.
이 경우 Nano 의 loop() 는 살아있어 다른 부분 (UART publish, LED 표시) 은 계속 돌지만 SHT read 만 죽는다.

그 결과 UART publish task 는 살아있고, 매 5초마다 마지막 값을 P4 로 전송하고,
P4 는 그것을 정상 값으로 인식해 MQTT 로 backend 에 보내고,
backend rule engine 은 그 stale 24°C 를 기준으로 판단해 계속 cooling ON 상태를 유지한다.
결과적으로 컴프레서가 18 시간 켜져 있었고, 챔버 안의 물이 얼었다.

### 8.4 Backend 측에서 추가로 발견된 별도 bug

사고를 파고들다가 backend 에서 별개의 잠재 버그 두 개도 발견됐다.
이번 사고의 직접 원인은 아니지만, 다른 시나리오에서 GPIO stuck 을 일으킬 수 있는 케이스였다.

1. **`broker.ts` — cache mismatch 로 evaluator skip**
   Rule 평가 시 `latestRule` 매칭 키에 `threshold` 값이 포함되어 있었다.
   사용자가 frontend 에서 threshold 를 바꾸면 in-memory 캐시의 key 와 DB rule 이 불일치해 evaluator 가 그 rule 을 skip 하고,
   결과적으로 어떤 GPIO 는 자동으로 꺼지지 못하는 상황이 발생했다.

2. **`index.ts` — manual control 이 auto rule 을 영구 무력화**
   사용자가 수동으로 릴레이를 조작하면 `auto_control_rules[].enabled = false` 를 DB 에 write 하는 path 가 있었다.
   즉 한번 수동 버튼을 누르면 자동제어가 **영구적으로 죽었다**. 사용자가 잊고 다시 켜지 않으면 다음 사고를 부를 씨앗이었다.

두 건 다 이번 사고와 별개로 fix 대상이었다.

### 8.5 적용한 hot-patch — Backend 5건 + Firmware 5건

**Backend 5건** (`legacy/server/backend/src/`):

| 파일 | 변경 | 성격 |
|---|---|---|
| `mqtt/broker.ts:~2261` | `latestRule` 매칭에서 `threshold` 키 제거, DB 값으로 mutation | cache mismatch 차단 |
| `mqtt/broker.ts:~1455` | sensor freeze 감지 (같은 signature 10분 warn / 30분 critical) | 5차 방어망 |
| `index.ts:~5742` | manual control 후 `enabled=false` 영구 변경 path 제거, 5분 TTL 만 lockout | manual button 부작용 제거 |
| `mqtt/recentlyHandler.ts:380` | 강우/강설센서 humidity 0-100 cap | payload sanity |
| `mqtt/recentlyHandler.ts:405` | Modbus 토양센서 soil_humidity 0-100 cap | payload sanity |

**Firmware 5건** (`legacy/kit-v3/`):

| 파일 | 변경 | 방어망 층 |
|---|---|---|
| `nano/nano_uart_protocol.cpp:127, 158` | `sendSensorData` / `sendHumiData` 의 humidity 0-100 cap (NaN/음수 포함) | payload sanity |
| `nano/nano.ino:55, 131` | `wdt_enable(WDTO_8S)` + loop 끝 `wdt_reset()` | **3차** |
| `nano/sensor_manager.cpp:94-119` | SHT20 30회 (5분) 연속 실패 reboot + temp+humi 90회 (15분) identical reboot | **1차 + 2차** |
| `p4/main/link_uart.c:104, 150` | P4 side humidity 0-100 cap (0x11, 0x01 path) | UART noise 보호 |
| `p4/sdkconfig.defaults:57` | `CONFIG_ESP_TASK_WDT_PANIC=y` | **4차** |

각 층이 어떤 실패 모드를 겨냥하는지가 다음 절의 핵심이다.

### 8.6 Nano 방어망 — 이번 사고 패턴을 직접 조준

이번 사고가 준 정확한 교훈은 이거였다: **"loop() 는 살아있어도 특정 subsystem 이 죽을 수 있다"**.
기존의 hardware watchdog (WDT) 은 loop() 가 완전히 hang 하는 경우만 잡는다.
하지만 SHT read 만 죽고 loop() 자체는 매초 도는 상황은 하드웨어 WDT 로는 잡히지 않는다.

그래서 `sensor_manager.cpp` 에 **소프트웨어 방어망** 을 추가했다.
직접 관련 스니펫:

```cpp
/* ── 펌웨어 freeze 감지 임계값 (18h cooling stuck 사고 재발 방지) ───────────
   - SHT_FAIL_REBOOT_THRESHOLD: sht.read() 가 N회 연속 실패 → I2C 버스 stuck 의심
   - IDENTICAL_REBOOT_THRESHOLD: temp+humi 가 정확히 같은 값으로 N회 → 센서 freeze 의심
   SENSOR_READ_INTERVAL = 10s 기준 → 30회 = 5분 / 90회 = 15분.
   둘 다 detected 면 WDTO_15MS 로 강제 reboot (Wire 가 hang 한 상태에서도 인터럽트 무관). */
static const uint16_t SHT_FAIL_REBOOT_THRESHOLD     = 30;   // 5분
static const uint16_t IDENTICAL_REBOOT_THRESHOLD    = 90;   // 15분

/* 안전망 #1 — SHT20 read fail 5분 연속 */
if (!shtOk) {
    if (++s_consecutiveShtFails >= SHT_FAIL_REBOOT_THRESHOLD) {
        wdt_enable(WDTO_15MS);
        while (1) { /* WDT reboot */ }
    }
} else {
    s_consecutiveShtFails = 0;
}

/* 안전망 #2 — 성공은 하는데 값이 15분 동안 identical */
if (shtOk) {
    if (s_haveLastSample && temp == s_lastSampleTemp && humi == s_lastSampleHumi) {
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
```

리부팅 트리거 방식이 재밌다:
`wdt_enable(WDTO_15MS)` 로 하드웨어 WDT 를 15ms 로 세팅한 뒤 무한 루프로 진입한다.
15ms 안에 아무도 `wdt_reset()` 을 호출하지 않으므로 AVR 하드웨어가 자동으로 리셋한다.
`esp_restart()` 같은 소프트 리셋 API 가 AVR 에는 없어서 이렇게 우회한다.
이 방식은 Wire 가 hang 한 상태에서도 (인터럽트 무관하게) 하드웨어 레벨에서 리셋되므로 확실하다.

3차 방어망은 loop() 자체가 hang 한 경우:

```cpp
/* nano.ino setup() */
wdt_enable(WDTO_8S);   // 8초 WDT

/* nano.ino loop() 끝 */
wdt_reset();
```

`loop()` 한 사이클이 8초를 넘기면 WDT 가 발동한다.
정상 loop 는 CO2 pulseIn(최대 1.3s) + I2C read(85ms) + TSL2591(100ms) + UART TX 다 합쳐도 1.5s 미만이라 여유가 충분하다.

### 8.7 P4 방어망 — TWDT panic

Nano 가 죽었다면 P4 는 상대적으로 여유가 있지만, P4 도 자체적으로 죽을 수 있다.
LVGL task 나 Wi-Fi 드라이버가 무한 루프에 빠지는 경우가 흔한 실패 모드다.

ESP-IDF 의 Task Watchdog (TWDT) 을 `CONFIG_ESP_TASK_WDT_PANIC=y` 로 세팅해서
TWDT trigger 시 그냥 panic + reboot 이 나오도록 했다.
`sdkconfig.defaults:57` 한 줄:

```
CONFIG_ESP_TASK_WDT_PANIC=y
```

기본 세팅은 warn 만 찍고 계속 도는데, 완제품 배포에서는 warn 는 아무도 안 보므로 그냥 죽고 다시 태어나는 게 낫다.

---

## 9. 다층 방어망 완성

첫 사고 fix 이후 방어망 구조를 그림으로 정리하면 이렇다.

```
     ┌────────────────────────────────────────────────────────────┐
     │  1차: Nano temp+humi 15분 identical → reboot               │
     │       ← "18h freeze" 사고 패턴 직접 방어                     │
     │       (loop 은 돌지만 센서만 stuck 인 상황)                   │
     ├────────────────────────────────────────────────────────────┤
     │  2차: Nano SHT20 5분 연속 fail → reboot                    │
     │       ← I2C 버스 물리 stuck                                 │
     ├────────────────────────────────────────────────────────────┤
     │  3차: Nano WDT 8s → reboot                                 │
     │       ← 코드 hang (loop 자체가 안 돎)                        │
     ├────────────────────────────────────────────────────────────┤
     │  4차: P4 TWDT_PANIC → reboot                               │
     │       ← P4 본체 stuck (Nano 는 살아있어도 상관없음)          │
     ├────────────────────────────────────────────────────────────┤
     │  5차: Backend stuck-detection (10분 warn / 30분 critical)  │
     │       ← 위 4층이 다 실패해도 최소 알림                        │
     └────────────────────────────────────────────────────────────┘
```

**한 층이 실패해도 다음 층이 잡는다.**

각 층이 겨냥하는 실패 모드가 서로 다르다는 것이 핵심이다.
"WDT 만 있으면 될 것 아닌가?" 라는 반론이 나올 수 있는데, 답은 명확하다:
**WDT 는 loop() 가 hang 한 경우만 잡는다**. 이번 사고는 loop() 는 살아있고 SHT read 만 죽었다.
그래서 애플리케이션 레벨 방어망 (1차, 2차) 이 반드시 필요했다.

반대로 애플리케이션 레벨 방어망만 있으면 되지 않느냐면 그것도 아니다.
Nano 의 sensor_manager 자체가 hang 하면 애플리케이션 방어망이 무력해진다. 그때 WDT 가 마지막 안전판.

정리하면:

- **1차/2차** = "loop 은 돌지만 특정 subsystem 이 lie 하는 경우" (semantic freeze)
- **3차** = "loop 이 아예 안 도는 경우" (hardware WDT — Wire hang)
- **4차** = "Nano 는 살아있어도 P4 가 죽은 경우"
- **5차** = "위 넷 다 실패 — 인간이 개입해야 하는 경우"

이 다층 구조는 그 자체가 사고에서 얻은 교훈의 응축이다.

---

## 10. 두번째 사고 — 2026-06-02 2h18m 네트워크 단절 + 32°C 폭주

첫 사고 fix 를 배포한 지 2 주 뒤, 같은 디바이스에서 완전히 다른 실패 모드가 나왔다.

### 10.1 증상

- **디바이스**: D-23A08CD8 (같은 유닛)
- **기간**: 2026-06-02 09:08:46 ~ 11:27:15 KST (**2시간 18분 29초**)
- **관측**: 챔버 온도 **22°C → 32°C 폭주** (사용자 현장 관찰)
- **backend 상**: 이 2시간 동안 publish 0건, GPIO 상태 변화 0건

### 10.2 사고 시퀀스

| KST | 이벤트 |
|---|---|
| 08:41:08 | GPIO5(냉각) ON — 27°C 도달, 정상 rule 평가 |
| 08:52:27 | GPIO5 OFF — 23°C, 정상 hysteresis |
| **09:08:27** | **마지막 정상 publish** (t=22°C, h=100%, cooling OFF) |
| 09:08:46 | publish 갭 시작 |
| 09:19:24 | backend offline 판정 (10분 timeout — 정상 동작) |
| 09:19:24 | **알림톡 발송 실패** (type whitelist 누락) |
| 09:08–11:27 | publish 0건, 다른 디바이스는 영향 없음 |
| 11:27:15 | 재연결 + 첫 publish (t=**31°C**, h=72%, cooling ON) |
| 11:39:04 | evaluator 가 auto rule 다시 마크 (27°C 초과, cooling ON) |

publish 갭을 SQL 로 확정:

```sql
WITH s AS (
  SELECT created_at,
         created_at - LAG(created_at) OVER (ORDER BY created_at) AS gap
    FROM sensor_data
   WHERE device_id='D-23A08CD8'
     AND created_at BETWEEN '2026-06-02 08:00+09' AND '2026-06-02 13:00+09'
)
SELECT to_char(created_at AT TIME ZONE 'Asia/Seoul','HH24:MI:SS'),
       EXTRACT(EPOCH FROM gap)::int
  FROM s
 WHERE gap > INTERVAL '15 seconds';
--   09:00:54    50s    (normal jitter)
--   09:01:59    19s    (normal jitter)
--   11:27:15  8329s    ← 단일 갭 2h 18m 29s
```

### 10.3 Root cause — 4건이 겹쳤다

**#1. 알림톡 미발송**
`kakaoAlimtalk.ts:489` 의 `shouldSendAlimtalk` type whitelist 에 `smartfarm-kit-v3` 가 빠져있었다.
사고 시점 코드:

```ts
const shouldSendAlimtalk = deviceType && [
  'smartfarm-cmd', 'smartfarm-log', 'smartfarm-nut',
  'smartfarm-cmd-v2', 'smartfarm-log-v2'
].includes(deviceType)
// device.type = 'smartfarm-kit-v3' → false → 알림톡 skip
```

즉 backend 는 offline 을 정상적으로 감지했지만, 알림톡을 보내는 코드 path 에서 필터링됐다.
사용자에게 알림이 안 갔고, 그래서 2시간 동안 아무도 뭐가 일어나는지 몰랐다.

**#2. 27°C 자동 cooling 미발화**
KITV3 의 Nano 자체 자동제어는 **팬만** 제어한다:

```cpp
// auto_controller.cpp:51-55
if (sensor.temperature >= AUTO_TEMP_THRESHOLD) actuators->setFan(true);
else                                            actuators->setFan(false);
```

Cooling 릴레이는 backend 의 sensor-based rule engine 이 판단해서 MQTT 로 명령을 내린다.
Wi-Fi/MQTT 가 끊긴 이 순간, backend 명령이 도달할 수 없으니 **cooling 이 발화할 수 없었다**.
팬만 계속 돌면서 온도가 22°C 에서 32°C 로 상승했다.

이것은 §3 에서 언급한 "Nano 는 최소한 (팬) 만 담당" 결정의 부작용이었다.
컴프레서 제어의 안전성 (전기 소모 · 서지) 을 이유로 Nano 에서 뺐는데,
정작 backend 가 끊긴 최악의 상황에 그 결정이 fail-open (아무도 cooling 을 못 켬) 을 만들었다.

**#3. P4 메인 WiFi 버튼 미동기**
`link_wifi.c` 의 `WIFI_EVENT_STA_DISCONNECTED` 핸들러가 네트워크 페이지의 작은 상태 라벨만 갱신하고 있었다.
메인 화면의 큰 WiFi 버튼 (`ui_app_wifi_set_status()`) 은 호출되지 않아 계속 "연결됨" 상태로 표시되고 있었다.
사용자가 냉장고팜 앞을 지나가면서 화면을 봐도 아무 이상 없어 보였다.

**#4. P4 WiFi/MQTT reconnect stuck**
정상적으로 라면 `MQTT_KEEPALIVE=25s` + `MQTT_RECONNECT_MS=3000` 이면 1분 안에 재접속해야 한다.
그런데 2시간 18분 동안 재연결이 안 됐다.
MQTT lib 의 keepalive 실패 후 socket 이 stale 이 됐고, MQTT task 는 살아있어서 publish 를 시도했지만 silent fail 하는 상태로 추정.

같은 시각 다른 디바이스는 정상 통신하고 있었으므로 ISP/AP 전체 단절은 아니었다.
P4 측 이 유닛의 Wi-Fi/MQTT 스택이 특정 상태에 들어가 못 빠져나온 것.

### 10.4 적용한 fix — 4건

**Backend (1건)**

```ts
// kakaoAlimtalk.ts:489 — type whitelist 에 kit-v3 추가
const shouldSendAlimtalk = deviceType && [
  'smartfarm-cmd', 'smartfarm-log', 'smartfarm-nut',
  'smartfarm-cmd-v2', 'smartfarm-log-v2',
  'smartfarm-kit-v3',   // ← 추가
].includes(deviceType)
```

**Firmware 3건** (`legacy/kit-v3/p4/main/`):

1. `link_wifi.c` — `WIFI_EVENT_STA_DISCONNECTED` 시 `ui_app_wifi_set_status(false, NULL)` 호출.
   메인 화면 WiFi 버튼이 즉시 "연결 안 됨" 색상으로 바뀐다.

2. `link_wifi.c` — `IP_EVENT_STA_GOT_IP` 시 `ui_app_wifi_set_status(true, s_wifi_ssid)`.
   재연결 시 즉시 "연결됨: SSID" 로 바뀐다.

3. `link_backend.c` — MQTT reconnect watchdog:

```c
/* FIX (2026-06-02): MQTT reconnect watchdog.
 * MQTT_EVENT_DISCONNECTED 가 MQTT_RECONNECT_DEADLINE_MS 이상 지속되면 esp_restart().
 * D-23A08CD8 사고 (09:08-11:27 KST, 2h18m 단절 + 22→32°C 폭주) 의 belt-and-suspenders:
 * keepalive 25s + reconnect_timeout 3000ms 가 정상 동작하면 도달 안 함. */
#define MQTT_RECONNECT_DEADLINE_MS (5 * 60 * 1000)

if (s_mqtt_disconnect_ms != 0 &&
    (now - s_mqtt_disconnect_ms) >= MQTT_RECONNECT_DEADLINE_MS) {
    ESP_LOGE(TAG, "MQTT reconnect watchdog: %lld ms without reconnect, restarting",
             (long long)(now - s_mqtt_disconnect_ms));
    vTaskDelay(pdMS_TO_TICKS(500));   /* log flush */
    esp_restart();
}
```

5분 동안 MQTT 재연결이 안 되면 그냥 P4 전체를 리부팅한다.
`MQTT_EVENT_CONNECTED` 시 `s_mqtt_disconnect_ms = 0` 으로 리셋되므로 정상 상황에서는 발동하지 않는다.
이건 첫 사고 fix 와 정확히 같은 사고 방식이다 — **최상위 안전판은 "죽고 다시 태어나는 것"**.

### 10.5 확장된 방어망

이번 사고 fix 를 합쳐서 방어망 층이 늘어났다:

```
Sensor 측 (2026-05-19, 첫번째 사고):
  1차: Nano temp+humi 15분 identical → reboot
  2차: Nano SHT20 5분 fail → reboot
  3차: Nano WDT 8s → reboot
  4차: P4 TWDT_PANIC → reboot

Network 측 (2026-06-02, 두번째 사고 — 신규):
  5차: P4 MQTT disconnect 5분 → esp_restart
  6차: backend offline 판정 시 알림톡 (kit-v3 포함)
  7차: P4 메인 화면 WiFi 버튼 즉시 동기

운영 측:
  8차: backend stuck-detection (10분 warn / 30분 critical)
```

### 10.6 명시적 미해결 — 정직해야 하는 부분

이번 fix 가 완전한 해결이라고는 못 한다.

- **단절 동안 cooling 이 발화 안 되는 본질은 유지된다.**
  Nano 가 cooling 을 자체 자동제어하도록 확장하면 되지만, 그건 별도 PR 이다.
  Backend rule 과 Nano rule 사이에서 "누가 ground truth 인가" 를 정하는 정책 결정이 먼저 필요하기 때문이다.

- **32°C 의 peak 시각은 여전히 미상이다.**
  단절 동안 sample 0건이라, 09:08 ~ 11:27 사이 어느 시점인지 알 수 없다.
  다음 유사 사고 대비를 위해 P4 에 온도 최고치 캐시 (RTC memory) 를 두는 것을 고려 중.

- **네트워크가 5분 이내 복구되면 여전히 fail-safe 없이 그 시간 동안 방치된다.**
  5분은 자동제어 dead time 으로는 여전히 길다.
  진짜 안전한 답은 Nano side cooling 자체 제어 (with lockout 규칙) 이다 — 다음 릴리즈 목표.

---

## 11. 원격 지원 — remote-webview

두 사고를 겪으면서 원격 지원 인프라의 중요성이 확실해졌다.

첫 사고 (18h freeze) 는 사용자가 직접 얼음을 발견해서 알렸다.
두번째 사고 (32°C 폭주) 는 사용자가 문을 열었다가 느껴서 알렸다.
둘 다 알림톡 시스템이 있음에도 결과적으로는 사용자 직접 관찰이 최초 감지 채널이었다.

이후 우리는 backend 상 `stuck-detection` 로직을 강화하고, remote-webview 를 상시 감시 툴로 활용하고 있다.

### 11.1 아키텍처

```
[사용자 P4]
    ├── LVGL frame buffer ──▶ JPEG encode (2fps) ──▶
    └── touch event <──────────────────────────────
                                                     │
                                                     ▼
                                       [backend proxy WebSocket]
                                                     │
                                    ┌────────────────┴────────────────┐
                                    ▼                                 ▼
                        [지원 담당자 브라우저]                 [MJPEG proxy]
                        SSL, 지원 도메인 sub-path              (CAM 스트림 통과)
```

- 별도 subdomain 로 배포 (도메인 익명화)
- 인증은 사용자 계정별 토큰 기반
- 지원 담당자는 화면 view 만 하는 read-only 모드와, 클릭 이벤트까지 프록시하는 write 모드가 있다
- write 모드는 사용자 명시적 승인 (매 세션마다) 후에만 활성화

### 11.2 사용 사례

- **초기 설치 지원** — 사용자 Wi-Fi 크리덴셜 입력을 실수 없이 도와줌
- **자동제어 rule tuning** — 사용자가 특정 식물에 맞는 threshold 를 잘 못 정할 때 원격 시연
- **사고 초기 대응** — backend 알람이 뜨면 담당자가 remote-webview 로 실제 화면 상태 확인 (offline 표시 잘 됐는지, sensor 값이 뭐로 찍히는지)

세번째가 특히 중요하다.
두번째 사고 fix 에서 "메인 화면 WiFi 버튼 즉시 동기" 를 추가한 이유가 여기에 있다 —
remote-webview 에서 담당자가 UI 를 봐도 이상 없어 보이면 사용자에게도 이상 없어 보이는 것이다.

---

## 12. legacy → NEW 마이그레이션 — 왜 KS X 3267 로 갔나

여기까지가 냉장고팜 (KITV3) 이야기다.
이 제품이 **legacy 라 불리는 이유** 를 마지막으로 정리한다.

### 12.1 자체 프로토콜의 한계

냉장고팜의 UART 프로토콜 (§6) 은 self-consistent 하고 단순하다.
하지만 그것이 성립하는 전제는 "한 케이스 안의 Nano ↔ P4 1:1 연결" 뿐이다.

만약:
- 온실 안에 센서 노드가 10개 붙어야 한다면?
- 다른 제조사에서 만든 EC 센서를 붙이고 싶다면?
- 정부 사업 (KS X 3267 표준 준수 요구) 에 참여하려면?

우리 자체 프로토콜은 이 요구를 못 받는다. 확장하려면 프로토콜 자체를 다시 설계하고,
그 이후 만드는 모든 노드에 그것을 심어야 한다.
그리고 다른 벤더가 우리 프로토콜에 맞춰줄 이유는 없다.

### 12.2 KS X 3267 — 스마트팜 국가 표준

한국은 스마트팜 통신에 대해 **KS X 3267** 이라는 국가 표준이 있다.
Modbus RTU over RS485, 9600 bps, 정해진 slot 인덱스에 정해진 measurement 값을 넣는 방식.

이 표준을 지키면:
- 다른 벤더의 센서 노드를 그대로 붙일 수 있다
- 다른 벤더의 액추에이터 노드에 명령을 보낼 수 있다
- 정부 실증 사업, 농업기술원 협력 사업에 참여할 수 있다
- 향후 R&D 자금 유치가 쉬워진다

즉 냉장고팜 은 완제품으로 팔되, **다음 세대 스택은 표준 기반으로** 라는 결정을 했다.

### 12.3 별도 저장소 — SerialLink KS X 3267 showcase

KS X 3267 스택은 별도 프로젝트로 분리해서 진행하고 있다.
Rust + axum + TimescaleDB backend, SvelteKit frontend, ESP32-S3 master + ESP32-C3 slave 조합.

공개 스냅샷은 별도 저장소로 관리:

> **[SerialLink KS X 3267 showcase](https://github.com/yeyebee/seriallink-showcase)** — KS X 표준 준수 스마트팜 스택, 마스터/슬레이브 노드, 검증 보고서 포함

냉장고팜의 사고 대응 경험 (특히 다층 방어망 아키텍처) 은 그대로 KS X 스택에도 반영됐다.
NEW 스택의 `firmware/p4/main/link_smartfarm.c` 에는 첫 사고 fix (`humidity 0-100 cap`) 가 동일 컨벤션으로 살아있다.
"belt-and-suspenders" 는 스택이 바뀌어도 살아남는 패턴이다.

---

## 13. 얻은 것

두 사고를 겪으며 배운 것들을 프로덕트 관점에서 정리하면 다음 네 가지.

### 13.1 "동작한다" 와 "24시간 넘게 안정" 은 다르다

시제품 완성 시점의 "동작한다" 는 절반의 완성이다.
그것이 24 시간 · 7 일 · 30 일 무인 운영에서 견디는지는 완전히 다른 문제다.

**시간 dimension 이 늘어날수록 등장하는 실패 모드는 지수적으로 늘어난다.**
5초짜리 데모에서는 절대 안 보이는 SHT20 stuck 이 18 시간 뒤에는 반드시 나온다.
5분짜리 스탠드얼론 테스트에서는 절대 안 보이는 MQTT socket stale 이 2 주 뒤에는 반드시 나온다.

이걸 잡는 유일한 방법은 **실제 배포해서 오래 굴려보는 것** 이었다.
사내에서 100시간 stress test 를 하는 것보다 사용자 현장에서 2주 굴리는 것이 훨씬 많은 버그를 잡아냈다.
프로덕트를 낼 계획이 있다면, 가능한 빨리 소수 유닛이라도 실 사용자에게 놓고 로그를 수집하는 것을 권한다.

### 13.2 다층 방어망은 각 층이 다른 실패 모드를 겨냥해야 한다

"WDT 하나만 잘 걸어두면 되지 않느냐" 라는 반론은 자연스럽다.
답은 "**아니다**". WDT 는 loop() 가 hang 한 경우만 잡는다.
loop() 는 살아있고 특정 subsystem 만 죽는 semantic freeze 는 애플리케이션 레벨 방어망이 필요하다.

우리 냉장고팜의 8층 방어망 각각이 서로 다른 실패 모드를 겨냥한다:

| 층 | 겨냥하는 실패 |
|---|---|
| 1 | Nano loop 정상 + sensor read 는 성공 리턴 but 값이 얼음 |
| 2 | Nano loop 정상 + sensor read 자체가 실패 |
| 3 | Nano loop 이 hang |
| 4 | P4 자체가 hang |
| 5 | P4 는 살아있지만 MQTT 가 stale |
| 6 | 위 다섯이 다 동작해도 - 알림 채널 확보 |
| 7 | 사용자가 화면만 보고도 상태 인지 |
| 8 | 운영자 수동 감지 - 콘솔 alert |

이 리스트를 짜 놓지 않고 그냥 "몇 개 있는 게 좋겠지" 로 방어망을 붙이면 대부분 같은 실패 모드에 중복 방어가 걸린다.
"어떤 실패 모드를 이 층이 잡는가" 를 각 층마다 명시적으로 답할 수 있어야 진짜 방어망이다.

### 13.3 최상위 안전판은 결국 "죽고 다시 태어나는 것"

두 사고 fix 의 최상위 방어망은 다 같은 패턴이다:

- Nano 안전망 1/2/3: `wdt_enable(WDTO_15MS)` + 무한 루프 → 하드웨어 리셋
- P4 안전망 4/5: TWDT / `esp_restart()`

이건 "우아하지 않은" 방어책처럼 보이지만, 실제로는 가장 신뢰할 수 있다.
문제의 원인을 정확히 몰라도 "죽고 다시 태어나면 대부분의 상태는 초기화" 라는 게 embedded 시스템의 경험칙이다.

**핵심은 리부팅이 안전한지를 미리 검증해 두는 것**.
Nano 는 setup() 에서 wdt_disable() 먼저 해서 재부팅 후 WDT storm 을 방지한다.
P4 는 리부팅 후 자동으로 WiFi 붙고, MQTT 재연결하고, LVGL UI 복원하는 시퀀스가 정상적으로 돈다.
그것을 검증해 두면 "리부팅 = 최후의 안전판" 이 성립한다.

### 13.4 표준화의 이유

냉장고팜 자체 프로토콜은 이 프로덕트 안에서는 완벽하게 동작한다.
CRC 를 안 넣어도 UART 노이즈로 문제 생긴 적이 없고, address 개념이 없어서 코드가 짧다.

하지만 그것을 다음 세대 스마트팜 (더 큰 규모, 이기종 노드 상호운용) 으로 확장하려면 표준이 필요하다.
자체 프로토콜은 **self-consistent 하지만 self-contained** 다.
자기 안에서는 완결되지만 밖으로는 나가지 못한다.

이 자각이 KS X 3267 프로젝트를 낳았다.
자체 프로토콜이 잘못됐다는 게 아니라, **다른 게임을 하려면 다른 규칙이 필요하다** 는 자각이다.

---

## 14. 정리와 남은 일

### 14.1 현재 상태

- **냉장고팜 (KITV3) 는 현재 운영 중.**
  사고 fix 배포 이후 실 사용자 유닛들이 안정적으로 돌고 있다.
  D-23A08CD8 (사고 당사 유닛) 도 fix 후 재발 없이 계속 작동.

- **다층 방어망은 8층까지 완성**. 각 층이 겨냥하는 실패 모드가 명시적으로 정의되어 있고,
  이번 두 사고와 유사한 패턴은 다 커버된다.

- **backend 알림 채널은 kit-v3 포함으로 정상화**.
  다음 유사 단절 시 사용자에게 알림톡이 확실히 발송된다.

### 14.2 다음 세대 — KS X 3267 스택

법정 표준 기반 스택은 별도 프로젝트로 활성 개발 중.
Rust axum + PostgreSQL/TimescaleDB backend, SvelteKit + WS realtime frontend,
ESP32-S3 master + ESP32-C3 slave 노드 + JC-ESP32P4-M3 HMI 조합.

호환성 획득으로 이기종 노드 상호운용, 정부 실증 사업 참여, 다른 벤더 센서 통합이 가능해진다.

공개 스냅샷 저장소:

> **[SerialLink KS X 3267 showcase](https://github.com/yeyebee/seriallink-showcase)**

여기에는 KS X 표준 검증 보고서, master/slave 노드 펌웨어, 배포 스크립트,
그리고 이 블로그 시리즈의 후속편 (표준 스택 구축기, 검증 방법론 등) 이 실려 있다.

### 14.3 남은 숙제

- **Nano 자체 cooling 자동제어** — 5분 dead time 을 없애려면 컴프레서 제어를 Nano 로 내려야 함.
  Backend rule 과의 ground truth 정책 결정이 선행 필요.
- **RTC memory 상 온도 peak 캐시** — 사고 중 sample 이 0건이면 사후 분석에서 peak 시각을 못 잡음.
  P4 RTC memory 에 지난 24h max/min 을 유지하면 재부팅 후에도 사고 흔적이 남음.
- **원격 지원 UX 개선** — 지원 담당자가 매번 사용자에게 별도 승인을 요청하는 것 대신,
  사용자 계정 세팅에서 "장기 위임" 옵션을 추가.
- **KS X 스택으로 완전한 이관** — 냉장고팜 다음 세대 모델은 KS X 표준 base 로 재설계 예정.

---

## 마치며

이 블로그는 냉장고팜 이 어떻게 만들어졌고, 어떻게 얼어붙었고, 어떻게 다시는 얼지 않게 됐는지에 대한 기록이다.
완제품 개발은 하드웨어와 펌웨어와 서비스와 사고 대응이 동시에 성립해야 한다는 것 —
이걸 시제품 단계에서 알아도 실제로 경험하기 전까지는 무게가 실감되지 않는다.

두 번의 사고가 우리에게 가르쳐 준 것은 아키텍처 다이어그램 위에 없다.
그것은 밤 늦게 사용자 알림톡을 받고 로그를 파는 시간 위에, DB 12,989 개 row 를 SQL 로 다시 그리는 시간 위에,
같은 사고가 다시는 안 나도록 방어망 한 층을 더 얹는 시간 위에 있다.

다음 세대 스택은 KS X 3267 이다. 그 이야기는 다음 글에서.

> **관련 저장소**: [SerialLink KS X 3267 showcase](https://github.com/yeyebee/seriallink-showcase)

---

*이 글은 냉장고팜 개발 과정의 실제 사고 로그와 코드 변경을 바탕으로 재구성한 것이다.
디바이스 식별자 (D-23A08CD8) 는 테스트 목적으로 그대로 남겨두었으며, 개인 정보나 서비스 호스트는 익명화했다.*
