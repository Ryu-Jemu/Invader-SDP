# arcade-shooter-java

> 점수·이동거리 매니저와 더블탭 순간이동·쿨다운 경계 검증을 확장한 2D 슈팅 게임

- **수행 시기 / 형태**: `2024.09 – 2024.12` (공개 정제 `2026.11`) · 소프트웨어개발실습 과목 합동 프로젝트 (Clove 팀 내 `ScoreManager`·누적 이동거리·더블탭 순간이동·쿨다운 UI 및 JUnit 테스트 담당 · **라이선스 없음, 학습·열람 전용**)
- **핵심 스택**: `Java` · `JUnit` · `Gradle`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/out/architecture-dark.svg">
  <img alt="Core 화면 제어 및 싱글턴 매니저 아키텍처" src="docs/diagrams/out/architecture-light.svg">
</picture>

## 핵심 기능
- **본인 직접 구현 (기록·기동 메커니즘)**: `ScoreManager` 신규 설계(적 등급×레벨·폭탄/피버 보너스·누적 점수 연동), 기체 누적 이동거리 계산·HUD 표시, 좌우 방향키 더블탭 순간이동 및 원형 쿨다운 게이지 구현
- **과목 통합 기능 및 무의존성 에셋 생성**: 7개 레벨·2인 모드·상점·업적 22종 통합 및 재배포 미허가 외부 리소스를 코드 기반 합성 오디오/배경 생성기(`tools/assetgen`)와 SIL OFL 폰트로 완전 대체

## 핵심 트러블슈팅 및 검증
- **반대 방향키 동시 입력 시 더블탭 오작동 및 좌표 동기화 누락 해결**
  - **원인**: 반대 방향키가 눌린 상태에서 더블탭 판정이 잘못 트리거되고, 순간이동 후 좌표 Setter가 이전 위치 필드를 갱신하지 않아 누적 이동거리가 비정상 합산되는 결함 발생
  - **해결**: `Ship` 내부로 더블탭 입력 상태·쿨다운 리셋 책임을 응집시키고 좌표 갱신 동기화를 수정한 뒤, 이동 벡터 `(30, 40) → 거리 50`·화면 좌우 경계·쿨다운 JUnit 5 테스트를 추가해 전체 32개 오프라인 테스트 통과 검증 ([상세 트러블슈팅](docs/troubleshooting.md))
- **빌드 잔존 상태 파일로 인한 테스트 오염 방지**: 런타임 평문 기록 파일(`build/` 하위)이 업적 단위 테스트에 간섭하는 문제를 규명해 `./gradlew clean test` 격리 실행 절차 정립
- **저작권·상표 고지**: 원작([RobertoIA/Invaders](https://github.com/RobertoIA/Invaders)) 무라이선스 계보에 따라 오픈소스 라이선스를 부여하지 않으며(열람·학습 전용), TAITO 및 상표권자와 무관한 비제휴 교육 산출물임([NOTICE](NOTICE) · [AUTHORS](AUTHORS))

## 빠른 실행
```bash
./gradlew run
./gradlew clean test
```

## 디렉터리 구조
```text
├── src/engine/      # Core 루프 · ScoreManager 등 싱글턴 매니저 · 업적 처리
├── src/entity/      # Ship(더블탭 순간이동·쿨다운·이동거리) · 적 편대 · 아이템
├── src/screen/      # 타이틀 · 인게임 · 정산 · 기록 화면
├── test/            # 이동거리·더블탭 경계 포함 JUnit 5 단위 테스트 32건
├── tools/assetgen/  # 칩튠 효과음·배경 결정론적 코드 생성기
└── docs/            # 아키텍처·다이어그램 근거표(CLAIMS)·트러블슈팅·ADR
```
