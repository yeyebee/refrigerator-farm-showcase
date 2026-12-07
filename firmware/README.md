# KITV3 냉장고팜 펌웨어 구성

2026년 7월 완제품의 구성입니다. 후속 개발기의 제어 구조는 [냉장고팜 v5](../docs/v5.md)에서 볼 수 있습니다.

냉장고팜은 세 개의 firmware 로 구성됩니다. 실 소스는 사설 저장소에 있고, 이 문서는
컴포넌트 구조 이해용 발췌입니다.

## 구성

```
firmware/
├── p4/                          # JC-ESP32P4-M3 (ESP-IDF)
│   ├── main/                    # LVGL UI, link_uart (Nano 통신), webview (CAM 스트림)
│   ├── nano_uart_echo/nano/     # Arduino Nano firmware (Arduino sketch)
│   ├── components/              # esp_lcd_jd9365, esp_lcd_gsl3680 (LCD/touch driver)
│   └── sdkconfig.defaults
├── esp32-cam/                   # ESP32-CAM (ESP-IDF, Arduino → IDF 마이그레이션본)
│   └── main/                    # HTTP MJPEG server
└── nano/                        # → p4/nano_uart_echo/nano/ (symlink)
```

## 하드웨어

```
┌─────────────────────────────────────────────────────────────┐
│  냉장고 케이스 (완제품)                                        │
│                                                             │
│  ┌────────────────────────┐   ┌───────────────────────┐    │
│  │ Arduino Nano           │   │ JC-ESP32P4-M3         │    │
│  │ (ATmega328P)           │   │ (LVGL UI 800×1280)    │    │
│  │                        │◀─UART─▶                    │    │
│  │ · I2C: SHT20 / TSL2591 │   │ · JD9365 LCD          │    │
│  │        MH-Z19B (CO2)   │   │ · GSL3680 touch       │    │
│  │ · Relay 5종:           │   │ · Wi-Fi backend link  │    │
│  │   FAN/HEATER/COOLING/  │   │ · webview (CAM)       │    │
│  │   LED/WATER            │   └───────────┬───────────┘    │
│  └────────────────────────┘               │                │
│                                           │ MJPEG HTTP     │
│                              ┌────────────▼────────┐       │
│                              │ ESP32-CAM           │       │
│                              │ (Wi-Fi MJPEG server)│       │
│                              └─────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ Wi-Fi + MQTT + REST
                              ▼
                     Backend (Node Express + Vite SPA)
```

## Nano ↔ P4 UART 프로토콜

자체 binary framing (KS X 3267 같은 표준 아님, 완제품 내부 통신):

```
0xA5 <length> <cmd> <payload...> 0x5A <checksum>
```

- **cmd 종류**: 센서 request/response, 릴레이 명령, ack
- **CRC 없이 checksum**: 8-bit XOR
- **이유**: 완제품 내부, low overhead 우선. 실시간 릴레이 응답성이 중요.

상세: [../docs/architecture.md](../docs/architecture.md) §Nano↔P4

## 빌드 / 플래시

### P4 (ESP-IDF)

```bash
cd p4
source ~/esp/esp-idf/export.sh
idf.py -p <PORT> flash monitor
```

### ESP32-CAM (ESP-IDF)

```bash
cd esp32-cam
source ~/esp/esp-idf/export.sh
idf.py -p <CAM_PORT> flash
```

### Nano (Arduino IDE)

1. Arduino IDE → File → Open → `nano/nano.ino` (또는 `p4/nano_uart_echo/nano/nano.ino`)
2. Tools → Board: Arduino Nano (Old Bootloader 또는 New)
3. Tools → Port: Nano 연결 USB
4. Sketch → Upload

**필요 라이브러리**:
- SHT2x by Rob Tillaart
- Adafruit TSL2591
- Adafruit Unified Sensor

## Watchdog / 방어망 요약

Firmware 상 다층 방어망 (사고 이후 구축, 상세는 [`../docs/incidents.md`](../docs/incidents.md)):

| 층 | 위치 | 트리거 |
|---|---|---|
| 1차 | Nano `sensor_manager.cpp` | temp+humi 15분 identical → reboot |
| 2차 | Nano `sensor_manager.cpp` | SHT20 5분 (30회) 연속 fail → reboot |
| 3차 | Nano `nano.ino` | WDT 8s (`wdt_enable(WDTO_8S)`) → hang 방어 |
| 4차 | P4 `sdkconfig.defaults` | `CONFIG_ESP_TASK_WDT_PANIC=y` → P4 hang 시 reboot |
| 5차 | Backend | Device online 인데 data stale → 알림톡·SMS·email |

## 관련 자매 프로젝트

이 저장소는 자체 UART 프로토콜 완제품 story 입니다. RS485 **KS X 3267 표준 준수** 방향의
스마트팜 통합 제어기는 별개 저장소에서 진행 중:

- **[SerialLink KS X 3267 showcase](https://github.com/yeyebee/seriallink-showcase)** — 표준 스택 (ESP32-S3 master + C3 slave + P4 HMI + Rust backend + SvelteKit)
