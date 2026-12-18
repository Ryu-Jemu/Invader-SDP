# arcade-shooter-java

> 점수·이동거리 매니저와 더블탭 순간이동·쿨다운 경계 검증을 확장한 2D 아케이드 슈팅 게임

- **수행 시기 / 형태**: `2024.09 – 2024.12` (공개 정제 `2026.11`) · 소프트웨어개발실습 9개 팀 합동 코드베이스 중 Clove 팀 소속 (본인 담당: `ScoreManager` 누적 점수·보너스, 이동거리 HUD, 더블탭 순간이동·쿨다운 게이지 및 JUnit 테스트 32건 구현)
- **핵심 스택**: `Java (Swing)` · `JUnit 5` · `Gradle`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/out/architecture-dark.svg">
  <img alt="Core·Screen·싱글턴 매니저 아키텍처" src="docs/diagrams/out/architecture-light.svg">
</picture>

## 핵심 기능
- **본인 직접 구현 (점수·이동거리 집계 및 순간이동 기동)**
  - **`ScoreManager` & 이동거리 HUD**: 스테이지 간 누적 점수 이월, 최고 기록 갱신, 보너스 연동 및 프레임별 유클리드 이동거리 실시간 집계 표시
  - **더블탭 순간이동 및 쿨다운 게이지**: 좌우 방향키 연속 입력 시간창 판정 기반 화면 경계 순간이동 및 쿨다운 시각 게이지 구현
- **과목 9개 팀 통합 기능 및 공개 에셋 정제**
  - 7개 레벨·아이템·2인 모드·상점·업적 22종 통합 루프 위에서 미허가 외부 이미지·사운드를 제거하고 코드 기반 합성 에셋 생성기(`tools/assetgen`)와 SIL OFL 폰트로 전면 교체

## 핵심 트러블슈팅 및 검증
- **양방향 키 교차 입력 시 더블탭 오발동 및 순간이동 좌표 이동거리 누락 해결**
  - **원인**: 좌·우 반대 방향키를 빠르게 번갈아 누를 때 직전 입력 방향 구분 없이 더블탭으로 오인식되고, 순간이동 시 좌표 Setter만 호출되어 누적 이동거리가 갱신되지 않는 결함 확인
  - **해결**: 동일 방향키 연속 탭만 인정하도록 입력 상태 기계를 보정하고 좌표 변경 경로에 거리 합산 로직을 통합한 뒤 `(30, 40) → 거리 50`, 음수 점수 방지, 쿨다운 경계 등 **JUnit 5 단위 테스트 32건** 전량 통과

## 빠른 실행
```bash
./gradlew test
./gradlew run
```

## 디렉터리 구조
```text
├── src/engine/ · src/entity/  # 게임 루프 · ScoreManager · 플레이어 더블탭 순간이동 · 이동거리 집계
├── src/screen/                # 메뉴 · 전투 · HUD 쿨다운/거리 표시 · 정산 화면
├── tools/assetgen/            # 제3자 에셋 대체용 칩튠 BGM·효과음·스프라이트 코드 생성기
└── test/                      # 점수·이동거리·순간이동·쿨다운 경계 JUnit 5 테스트 32건
```

## 라이선스 및 고지
- 원작([RobertoIA/Invaders](https://github.com/RobertoIA/Invaders))의 무라이선스 계보 및 다수 과목 기여자([AUTHORS](AUTHORS)) 저작권을 존중하여 별도 오픈소스 라이선스를 부여하지 않으며 GitHub 약관 범위 내 **학습·열람 전용**으로만 공개(번들 폰트 `Press Start 2P`는 [SIL OFL 1.1](res/fonts/OFL.txt) 적용, TAITO 및 상표권자와 무관한 비제휴 교육 산출물)
