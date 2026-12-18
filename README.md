# arcade-shooter-java

- **한 줄 요약**: 점수·이동거리 매니저와 더블탭 순간이동·쿨다운 경계 검증을 확장한 2D 아케이드 슈팅 게임
- **수행 시기 / 형태**: `2024.09 – 2024.12` 학부 9개 팀 합동 프로젝트(Clove 팀원 · GitHub PR·CODEOWNERS·CI 협업) 및 `2026.11` 개인 공개 정제
- **본인 담당**: [2024 학기 구현] 점수 영속화(`ScoreManager`), 프레임별 이동거리 산출·순간이동 거리 편입 차단 및 더블탭 다중 키 간섭 보정 / [2026.11 공개 정제] 무의존성 합성 에셋 생성기(`tools/assetgen`) 및 JUnit 5 단위 테스트 `32건` 확장
- **핵심 스택**: `Java` · `JUnit 5` · `Gradle`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/out/architecture-dark.svg">
  <img alt="Core·Screen·싱글턴 매니저 아키텍처" src="docs/diagrams/out/architecture-light.svg">
</picture>

## 핵심 기능
- **본인 직접 구현 (점수·이동거리 집계 및 더블탭 순간이동 기동)**
  - **`ScoreManager` & 이동거리 HUD**: 스테이지 간 누적 점수 이월, 최고 기록 영속화, 보너스 연동 및 프레임별 이동거리 실시간 집계 표시
  - **더블탭 순간이동 및 쿨다운 게이지(`Ship.java`)**: 좌우 방향키 연속 입력 시간창(`500ms`) 판정 기반 화면 경계 순간이동 및 쿨다운(`3,500ms`) 시각 게이지 구현
- **과목 9개 팀 통합 루프 및 공개용 합성 에셋 정제**
  - 7개 레벨·아이템·2인 모드·상점·업적 22종 통합 코드베이스에서 미허가 제3자 이미지·사운드를 전량 제거하고 코드 기반 합성 에셋 생성기(`tools/assetgen`)와 SIL OFL 폰트로 대체

## 핵심 트러블슈팅 및 검증
- **반대 방향키 교차 입력 오발동 및 순간이동 거리 편입·위치 이중 필드 불일치 해결**
  - **원인**: 좌·우 키를 교차 연타할 때 방향 구분 없이 더블탭(`500ms`)으로 오인식되고, 순간이동 시 임시 좌표 보정(`-689`) 및 위치 이중 필드 미동기화로 이동거리 HUD가 비정상 급증하는 결함 확인
  - **해결**: 동일 방향 연속 탭만 인정하도록 입력 상태 기계를 보정하고, 순간이동 프레임은 `activeDoubleTab` 플래그로 이동거리 합산에서 제외하며 위치 필드를 일관 동기화
  - **검증 및 설계 경계**: `(30, 40) → 거리 50`, 음수 점수 방지, 더블탭 시간창(`500ms`)·쿨다운(`3,500ms`) 경계 등 **JUnit 5 단위 테스트 `32건` 통과**(도메인·수식 단위 검증 기준이며 Swing UI 키 이벤트 전체 E2E 자동 테스트는 범위 외)

## 빠른 실행
```bash
./gradlew test
./gradlew run
```

## 디렉터리 구조
```text
├── src/engine/ · src/entity/  # 게임 루프 · ScoreManager · Ship 더블탭(500ms)/쿨다운(3500ms)
├── src/screen/                # 메뉴 · 전투 · HUD 쿨다운/거리 표시 · 정산 화면
├── tools/assetgen/            # 제3자 에셋 대체용 칩튠 BGM·효과음·스프라이트 코드 생성기
└── test/                      # 점수·이동거리·순간이동·쿨다운 경계 JUnit 5 단위 테스트 32건
```

## 라이선스 및 고지
- 원작([RobertoIA/Invaders](https://github.com/RobertoIA/Invaders)) 무라이선스 계보 및 다수 기여자([AUTHORS](AUTHORS)) 저작권 보호 목적의 학습·열람 전용 공개(별도 오픈소스 라이선스 미부여)
- 번들 폰트 `Press Start 2P`([SIL OFL 1.1](res/fonts/OFL.txt)) 적용, TAITO 등 상표권자 비제휴 교육 산출물
