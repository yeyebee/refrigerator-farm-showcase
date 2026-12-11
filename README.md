# 냉장고팜

냉장고 안에 작은 재배실을 만들었습니다. 문 앞의 터치 화면에서 식물 주변의 온습도와 조명 상태를 확인하고, 자리를 비운 동안에는 장치가 저장한 일정에 따라 조명을 켜고 물을 줍니다.

![냉장고팜 v5 실물 터치 화면. 상추 참고 이미지 옆에 온도·습도·조도·이산화탄소가 표시된다.](docs/images/v5-p4-cultivation.png)

*냉장고팜 v5 개발기의 P4 화면. 숫자는 시험용 모의 센서 보고값이며, 상추 사진은 작물 참고 이미지입니다.*

## v5 개발기에서 확인한 것

| 궁금한 점 | 어디서 확인하나요? |
|---|---|
| 조명이 왜 켜졌을까? | P4에서 온도 카드를 누르면 측정값, 장치에 적용된 규칙, 실제로 보고한 출력 상태를 함께 봅니다. |
| 다음 단계의 급수 시간을 바꿔도 될까? | 웹과 Android에서 재배 단계를 편집합니다. 편집 중 단계가 바뀌면 새 급수 설정과 작성하던 초안을 비교할 수 있습니다. |
| 이번 주에 냉각 설정을 조정할 근거가 있을까? | 웹 재배 탭에서 최근 7일의 온습도·CO₂·조도와 냉각 출력 이력을 검토합니다. AI가 참고한 구간과 관찰 기준을 공개하며, 운영자가 적용 여부를 결정합니다. |
| 외출 중 알림이 오면 무엇을 볼 수 있을까? | Android 푸시를 누르면 해당 냉장고팜의 알림 기록이 열립니다. 현장에서는 P4로 같은 사건을 확인 처리할 수 있습니다. |

개발기에 22 → 27 → 22 °C를 입력했을 때 조명은 어떻게 반응했는지, 7일 중 이틀만 기록이 있을 때 AI가 무엇을 제안했는지 화면과 함께 정리했습니다. [v5 개발기와 검증 기록](docs/v5.md)

## 냉장고팜의 두 세대

| | KITV3 완제품 | v5 개발기 |
|---|---|---|
| 장치 안에서 | Arduino Nano가 센서와 릴레이를 맡고 P4가 터치 UI, ESP32-CAM이 영상을 담당 | ESP32-S3가 센서와 출력 14개를 담당하고 P4가 터치 UI를 제공 |
| 장치 밖에서 | Node.js 서버에서 원격 제어와 장애 알림을 제공 | Rust 서버가 설정·이력·알림을 관리하고 웹과 Android가 공유 |
| 읽을거리 | [KITV3 시스템 구조](docs/architecture.md) · [펌웨어 구성](firmware/README.md) | [v5의 현장 제어와 재배 분석](docs/v5.md) · [v5 구조](docs/v5-architecture.md) |

두 세대 사이에는 시제품 v4가 있었습니다. 판단을 서버에서 장치로 옮긴 첫 세대입니다. 세 세대의 차이, 출력 14개와 묶음, 장치가 스스로 지키는 보호, 어디까지 실물로 확인했는지는 [v5 구조](docs/v5-architecture.md)에 정리했습니다.

KITV3에서는 센서값이 멈춘 채 냉각이 18시간 계속된 적이 있습니다. 또 다른 날에는 네트워크가 2시간 18분 끊긴 사이 내부 온도가 32 °C까지 올랐습니다. 당시의 진단과 장치·서버에 더한 다섯 단계 방어책을 읽을 수 있습니다. [사고 분석](docs/incidents.md) · [개발기 원문](blog-post.md)

## 공개 자료

이 저장소에는 제품 구조, 화면, 개발 검증 기록을 싣습니다. 초판과 이번 개정판은 각각 고정된 버전으로 인용할 수 있습니다. [KITV3 초판](https://github.com/yeyebee/refrigerator-farm-showcase/tree/v1.0-blog) · [v5 개정판](https://github.com/yeyebee/refrigerator-farm-showcase/tree/v1.1-blog) · [v5 구조 추가판](https://github.com/yeyebee/refrigerator-farm-showcase/tree/v1.2-blog) · [MIT 라이선스](LICENSE)

여러 제조사의 센서와 제어기를 RS485로 연결하는 KS X 3267 통합제어기의 개발 기록도 공개하고 있습니다. [SerialLink 통합제어기 쇼케이스](https://github.com/yeyebee/seriallink-showcase) · 키트 1세대부터 이어지는 [제품군 계보](https://github.com/yeyebee/seriallink-showcase/blob/main/docs/product-family.md) · [레거시 서버에서 Rust 서버로 옮기는 과정](https://github.com/yeyebee/seriallink-showcase/blob/main/docs/server-migration.md)
