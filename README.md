# 냉장고팜 — 냉장고 형태 스마트팜 완제품

> 미니 냉장고 케이스 안에 P4 + Arduino Nano + ESP32-CAM 3-tier 조합으로 만든 실내용 스마트팜
> 완제품의 개발기와, 24시간 운영에서 겪은 두 건의 사고를 5중 다층 방어망으로 안정화한 기록의
> 공개 스냅샷입니다.

**개인 개발 프로젝트**. 이 저장소는 실 개발 저장소(사설) 의 아키텍처·사고 대응·블로그 원고를
독자가 참조할 수 있도록 정리한 공개 스냅샷이며, 실 소스와 운영 좌표는 포함하지 않습니다.

---

## 무엇이 냉장고팜인가

**냉장고 케이스 활용** — 단열·밀폐·조명 제어가 이미 완비된 미니 냉장고 케이스를 실내 스마트팜
플랫폼으로 재활용. 유리온실이 어울리지 않는 실내 · 소량 재배 · 판매 채널 대상.

**하드웨어 3-tier** (완제품 내부):
- **Arduino Nano (ATmega328P)** — 센서 I2C (SHT20/TSL2591/MH-Z19B) + 릴레이 5종 (FAN/HEATER/COOLING/LED/WATER)
- **JC-ESP32P4-M3** — LVGL UI (800×1280 MIPI DSI) + Wi-Fi backend 링크 + webview
- **ESP32-CAM** — 내부 상태 실시간 MJPEG stream (P4 webview 로 표시)

**통신**:
- Nano ↔ P4 : 자체 UART binary protocol (0xA5/0x5A markers) — 완제품 내부, low overhead
- P4 ↔ Backend : Wi-Fi + MQTT + REST
- CAM → P4 : Wi-Fi MJPEG (P4 는 raw frame decode)

**Backend** : Node Express + Vite SPA (legacy) — 자동제어 룰, 알림톡·SMS·email, 원격 지원 remote-webview.

---

## 사고 대응이 이 프로젝트의 핵심

첫 사고 (D-23A08CD8, 2026-05-17) 는 **18시간 cooling stuck**. SHT20 이 I2C bus 상 freeze
되고 Nano 는 마지막 값 유지, 자동제어는 그 값 기준으로 계속 cooling ON — 냉장고 내부 결빙.

두번째 (2026-06-02) 는 **2h18m network stuck + 32°C 폭주**. Wi-Fi 재연결 후 MQTT 재접속
실패, 그 사이 heater 켜진 채로 지속, 알림톡 실패로 사용자에게 즉시 안 감.

결과적으로 5중 방어망 구축:

```
1차: Nano temp+humi 15분 identical  → reboot
2차: Nano SHT20 5분 (30회) fail     → reboot
3차: Nano WDT 8s                    → hang 방어
4차: P4 TWDT panic                  → P4 hang 방어
5차: Backend stuck detect            → 알림톡·SMS·email 이중화 → 사용자 원격 개입
```

**"동작한다" ≠ "24시간 안정"** 을 배운 프로젝트. 상세: [docs/incidents.md](docs/incidents.md).

---

## 저장소 구성

```
refrigerator-farm-showcase/
├── README.md                # ← 지금 이 파일
├── LICENSE                  # MIT
├── blog-post.md             # 개발기 원고 (제품 story + 사고 대응 서사)
├── docs/
│   ├── architecture.md      # 3-tier hardware · Nano↔P4 프로토콜 · CAM 스트림 · LVGL UI
│   └── incidents.md         # 사고 2건 상세 + 다층 방어망 구축 과정
└── firmware/
    └── README.md            # 컴포넌트 요약 (p4/nano/esp32-cam)
```

---

## 어디부터 읽으면 좋을까

**블로그 서사부터** — [blog-post.md](blog-post.md) 는 제품 아이디어에서 사고 대응·판매 준비
까지 전 과정을 시간 순서로. 특정 부분만 궁금하면:

| 관심사 | 문서 |
|---|---|
| 하드웨어 구조·통신 프로토콜 | [docs/architecture.md](docs/architecture.md) |
| 사고 case study + 방어망 | [docs/incidents.md](docs/incidents.md) |
| Firmware 컴포넌트 · 빌드 | [firmware/README.md](firmware/README.md) |

---

## 관련 자매 프로젝트

**냉장고팜** 은 자체 UART 프로토콜 기반 완제품입니다. RS485 **KS X 3267 표준 준수** 방향의
스마트팜 통합 제어기는 별개 저장소에서 진행 중이며, 다른 서사 · 다른 스택입니다:

- **[SerialLink KS X 3267 showcase](https://github.com/yeyebee/seriallink-showcase)** — 표준 스택 (ESP32-S3 master + C3 slave + P4 HMI + Rust + TimescaleDB + SvelteKit)

두 프로젝트는 같은 저자 (yeyebee) 의 스마트팜 시리즈이지만 목표가 다릅니다:

| | 냉장고팜 (이 저장소) | SerialLink KS X 3267 |
|---|---|---|
| 성격 | 완제품 (실내 소형) | 표준 준수 제어기 (이기종 확장) |
| 하드웨어 | P4 + Nano + ESP32-CAM | ESP32-S3 + C3 + P4 |
| 프로토콜 | 자체 UART binary | RS485 Modbus RTU (KS X 3267) |
| Backend | Node Express + Vite SPA | Rust axum + TimescaleDB |
| 서사 톤 | 제품 개발·사고 대응 | 표준 준수·검증 |

---

## 이 저장소의 성격

이 저장소는 **참조·인용 목적**입니다. Clone 해서 그대로 돌리는 튜토리얼이 아닙니다:

- 실 firmware 빌드는 별도 사설 저장소에 있음 (독자가 재현하려면 실 하드웨어 + 냉장고 케이스 필요)
- 서버 코드는 발췌만 (실 배포 좌표·자격증명·secret 은 포함하지 않음)
- 사고 로그·백엔드 코드는 개념 수준

원본 사설 저장소는 유지보수 중이며, 이 저장소는 **블로그 발행 시점의 스냅샷**입니다.

---

## 인용

블로그·논문·기술문서에서 이 저장소를 인용하려면:

```
냉장고팜 — 냉장고 형태 스마트팜 완제품 개발기 (2026).
https://github.com/yeyebee/refrigerator-farm-showcase (tag: v1.0-blog)
```

---

## 라이선스

[MIT](LICENSE). 개인 개발 프로젝트.
