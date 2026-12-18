# arcade-shooter-java

- **한 줄 요약**: 점수·이동거리 매니저와 더블탭 순간이동·쿨다운 경계 검증을 확장한 2D 아케이드 슈팅 게임
- **수행 시기 / 형태**: `2024.09 – 2024.12` 학부 9개 팀 합동 프로젝트(Clove 팀원 · GitHub PR·CODEOWNERS·CI 협업) 및 `2026.11` 개인 공개 정제
- **핵심 스택**: `Java` · `JUnit 5` · `Gradle`

## 아키텍처 · 화면 전이 및 합성 에셋 결과물

| 코드 생성 합성 스테이지 배경 (`tools/assetgen`) | 60fps 게임 루프 · 매니저 호출 구조 | 전체 화면 전이 흐름 (`Screen Flow`) |
| :---: | :---: | :---: |
| <img src="res/backgrounds/level-1.png" width="220" alt="코드 생성기로 합성한 스테이지 배경 에셋" /> | <img src="docs/diagrams/out/game-loop-light.png" width="290" alt="60fps 게임 루프 및 매니저 호출 구조" /> | <img src="docs/diagrams/out/screen-flow-light.png" width="290" alt="전체 게임 화면 전이 다이어그램" /> |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/out/architecture-dark.svg">
  <img alt="Core·Screen·싱글턴 매니저 아키텍처" src="docs/diagrams/out/architecture-light.svg">
</picture>

## 내 역할 및 수행 작업
- **역할**: 9개 팀 합동 코드베이스 내 Clove 팀 기능 개발 담당(`2024.09–12`) 및 오픈소스 컴플라이언스 에셋 생성기·단위 테스트 확장 개인 정제(`2026.11`)
- **수행 작업**
  - **`ScoreManager` 점수 영속화 및 이동거리 HUD(`2024` 학기 구현)**: 스테이지 간 누적 점수 이월, 최고 기록 저장, 보너스 연동 및 프레임별 유클리드 이동거리 실시간 HUD 집계 구현
  - **더블탭 순간이동(`500ms`) · 쿨다운 게이지(`3,500ms`) 구현(`Ship.java`)**: 좌우 동일 방향 연속 입력 판정 기반 화면 경계 순간이동 및 HUD 쿨다운 게이지 구현
  - **무의존성 합성 에셋 생성기 및 JUnit 5 테스트 32건 확장(`2026.11` 공개 정제)**: 미허가 외부 이미지·사운드를 대체하는 순수 Java 칩튠 BGM·효과음·배경 코드 생성기(`tools/assetgen`)와 도메인 경계 단위 테스트 `32건` 작성

## 핵심 기능
- **더블탭 기동 및 실시간 전투 통계 HUD**: 체력·점수·코인·플레이 시간에 더해 실시간 이동거리와 순간이동 쿨다운 상태를 60fps 루프에서 렌더링
- **9개 팀 합동 확장 게임 루프**: 7개 레벨·아이템·적 다양화·2인 협동 모드·상점 업그레이드·업적 22종 통합 플레이 지원

## 문제 해결 과정 및 성과
- **반대 방향키 교차 연타 오발동 및 순간이동 거리 급증 결함 해결**
  - **문제 및 원인**: 좌·우 반대 키를 `500ms` 안에 교차 입력할 때 더블탭으로 오인식되고, 순간이동 시 임시 좌표 보정(`-689`) 및 위치 이중 필드 미동기화로 누적 이동거리가 비정상 급증하는 버그 확인
  - **해결 과정**: 직전 탭 방향 일치 조건을 추가해 반대 방향 간섭을 차단하고, 순간이동 프레임은 `activeDoubleTab` 플래그로 이동거리 합산에서 제외하며 위치 이중 필드를 일관 동기화
  - **검증 및 성과**: `(30, 40) → 거리 50`, 음수 점수 방지, 더블탭 시간창(`500ms`)·쿨다운(`3,500ms`) 경계 등 **JUnit 5 단위 테스트 `32건` 전량 통과**(도메인·수식 단위 검증 기준이며 Swing UI 키 이벤트 E2E 자동 테스트는 범위 외) 및 저작권 클린 빌드 달성

## 빠른 실행
```bash
./gradlew test
./gradlew run
```

## 디렉터리 구조
```text
├── src/engine/ · src/entity/  # 게임 루프 · ScoreManager · Ship 더블탭(500ms)/쿨다운(3500ms)
├── src/screen/                # 메뉴 · 전투 · HUD 쿨다운/거리 표시 · 정산 화면
├── tools/assetgen/            # 제3자 에셋 대체용 칩튠 BGM·효과음·배경 이미지 코드 생성기
└── test/ · docs/              # JUnit 5 단위 테스트 32건 및 아키텍처·루프·화면 전이 도식
```

## 라이선스 및 고지
- 원작([RobertoIA/Invaders](https://github.com/RobertoIA/Invaders)) 무라이선스 계보 및 다수 기여자([AUTHORS](AUTHORS)) 저작권 보호 목적의 학습·열람 전용 공개(별도 오픈소스 라이선스 미부여)
- 번들 폰트 `Press Start 2P`([SIL OFL 1.1](res/fonts/OFL.txt)) 적용, TAITO 등 상표권자 비제휴 교육 산출물
