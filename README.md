# Starlight Chronicles

**AI 활용 게임 개발 포트폴리오 · 조성호 · 1인 기획·개발 · Unity / C#**

## 포트폴리오 문서

**[PDF 보기 · 17쪽](docs/portfolio/Starlight_Chronicles_Portfolio.pdf?raw=true)** · **[PPTX 다운로드 · GIF 포함](docs/portfolio/Starlight_Chronicles_AI_Portfolio.pptx?raw=true)** · [플레이 영상](https://youtu.be/G9FgYX6wWyw) · [Windows 빌드](#게임-실행)

협동 보스전에서 참가자의 공격이 늦게 보이는 문제를 어떻게 풀었는지, Codex가 제안한 방법 중 무엇을 채택하고 보류했는지 정리했습니다. 기획서와 코드 대조, 전투 이미지 제작, 저장 오류 재현 과정도 함께 담았습니다.

<p align="center">
  <a href="https://youtu.be/G9FgYX6wWyw"><img src="docs/portfolio/Title.png" width="640" alt="Starlight Chronicles 타이틀 화면을 누르면 YouTube 플레이 영상이 열립니다"></a>
</p>

## 프로젝트 개요

몬스터를 사냥해 얻은 장비를 강화하고, 키운 캐릭터로 혼자 또는 다른 플레이어와 보스에 도전하는 Windows용 2D 횡스크롤 액션 RPG입니다. 메이플스토리의 이동과 성장 방식을 참고한 개인 프로젝트입니다.

- **개발 환경**　Unity 6000.4.8f1 · C# · Netcode for GameObjects · Lobby · Relay · Google Sheets
- **기획 자료**　[기획 요약](docs/GAME_DESIGN.md) · [GDD v4.1 통합본](docs/Project_Maple_Legacy_GDD_v4_1_Detailed.pdf) · [개정 부록](docs/Project_Maple_Legacy_GDD_v4_1_Amendment.md)
- **구현 자료**　[공개 C# 소스 300개](Source/Assets) · [코드 안내](docs/CODE_GUIDE.md) · [Unity 데모](#unity-데모-실행) · [외부 리소스](docs/THIRD_PARTY_RESOURCES.md)

## AI 활용 사례

### 협동 전투에서 공격 동작을 어디까지 먼저 보여 줄까

방장 화면에서는 자연스러웠던 공격이 참가자 화면에서는 늦게 시작됐습니다. Codex는 입력 직후 참가자 화면에 공격 동작을 먼저 보여 주는 방법을 제안했습니다. 이동 중에 검기를 쏘면 화면에 보이는 캐릭터와 서버가 정한 발사 위치가 어긋날 수 있어, 먼저 표시할 동작을 좁혔습니다.

| 검토한 방법 | 결정과 이유 |
| --- | --- |
| 공격 동작 먼저 표시 | 검기가 없는 기본 공격의 [준비 자세](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L733-L741)만 먼저 보여 줍니다. 공격 실행과 피해는 서버가 확정합니다. |
| 위치 보간 시간 단축 | 참가자가 직접 조작하는 캐릭터만 [위치 보간 상한](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L228-L235)을 0.10초에서 [0.04초](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L64)로 낮췄습니다. |
| 이동 예측과 서버 보정 | 예측 위치가 서버의 판정과 다를 때 위치를 다시 맞추는 처리가 필요해 보류했습니다. |

### 기획부터 재검사까지

| 발표 자료 | AI에 요청한 작업 | 직접 판단하고 확인한 내용 |
| --- | --- | --- |
| 5–6쪽 · 기획 | 기획서의 캐릭터 참가 조건과 경험치 이월 규칙을 코드와 대조 | [캐릭터 저장 시점](Source/Assets/01_Scripts/Network/NetworkSessionController.cs#L665-L694)과 여러 레벨이 오를 때마다 [초과 경험치의 90%](Source/Assets/01_Scripts/Constants.cs#L81)를 [이월하는 반복문](Source/Assets/01_Scripts/Player/Stat/PlayerStat.cs#L227-L233) 확인 |
| 9–11쪽 · 전투와 배경 | 보스의 베기 동작을 6장에서 14장으로 세분화하고 채도와 대비를 낮춘 원경 생성 | 전체 동작 0.7초와 타격 시점 0.3초 유지. 기존 발판이 새 배경과 구분되는지 미리보기에서 확인 |
| 12–14쪽 · 개발 도구 | 몬스터의 탐지 범위와 추적 대상을 표시하고 퀘스트 검사 도구 구현 | [기존 탐지 결과만 읽어 표시](Source/Assets/01_Scripts/Debug/MonsterDetectionDebugger.cs#L19-L62). [에디터에서 저장 실패와 재시도 재현](Source/Assets/01_Scripts/Debug/QuestValidation/Editor/QuestValidationRunner.cs#L729-L773) 후 별도 Unity 자동 검사로 보상 중복 여부 확인 |
| 15–16쪽 · 저장 복원 | 같은 저장을 불러올 때마다 최대 HP가 400씩 늘어나는 원인 추적 | [직업별 기본 능력치](Source/Assets/01_Scripts/Player/Stat/PlayerStat.cs#L317-L325)부터 다시 계산하도록 변경. 장비 조건을 바꿔 재검사 |

## 검증 기록

**이동과 점프 · 8쪽**

같은 PC에서 Unity Editor와 Player 2를 연결했습니다. 참가자 입력을 Unity에 넣은 뒤 해당 방향으로 0.1유닛 이동할 때까지 설정별로 3회 측정한 중앙값입니다.

| 참가자 동작 | 보간 상한 0.10초 | 보간 상한 0.04초 |
| --- | ---: | ---: |
| 좌우 이동 | 127 ms | 98 ms |
| 점프 | 66 ms | 53 ms |

키보드 입력과 모니터 표시 시간은 측정 범위에서 제외했습니다. 외부망에서의 반응 시간은 별도 확인이 필요합니다.

**능력치 복원 · 15–16쪽**

장비가 없는 5레벨 캐릭터의 최대 HP가 저장 직전 550에서 2회차 복원 시 950, 3회차에는 1,350으로 증가했습니다. 수정 후 미착용, 일반 장비 3부위, 3단계 강화 장비 3부위에서 2·3회차를 비교한 6건 모두 저장 직전 능력치와 일치했습니다.

[개발 중 검사 기록](docs/VERIFICATION.md) · [QA 포트폴리오와 통합 보고서](https://github.com/whtjdgh1931/starlight-chronicles-code-samples#검증-기록)

## 핵심 게임 구현

[협동 입력과 서버 판정](01-coop-input.md) · [보스 공격 예고와 발사 경로](02-boss-telegraph.md) · [전투 보상 저장과 재시도](03-battle-result-save.md) · [클라이언트 개발 포트폴리오](https://github.com/whtjdgh1931/starlight-chronicles-code-samples)

## 게임 실행

[Windows ZIP 다운로드](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio/releases/download/portfolio-demo-v1/Starlight-Chronicles-Windows.zip) · [릴리스 portfolio-demo-v1](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio/releases/tag/portfolio-demo-v1)

1. ZIP 파일 전체를 압축 해제합니다.
2. 압축을 푼 폴더에서 `Starlight Chronicles.exe`를 실행합니다.

외부 리소스와 글꼴 라이선스 고지는 ZIP의 `THIRD-PARTY-NOTICES.txt`를 참고하세요.

## Unity 데모 실행

1. 이 저장소를 내려받아 Unity Hub에 [UnityDemo](UnityDemo) 폴더를 추가합니다.
2. Unity **6000.4.8f1**에서 `Assets/Scenes/PortfolioDemo.unity`를 열고 Play를 누릅니다.
3. **Start boss attack**을 눌러 조준을 시작합니다. 분홍색 예고가 플레이어 위치를 추적하고 금색으로 바뀌면 경로가 확정됩니다. **Lane** 버튼으로 경로를 벗어나 회피할 수 있습니다.

이 데모는 보스의 조준과 회피만 따로 실행할 수 있도록 Unity 기본 GUI로 제작했습니다. 전체 게임은 위 Windows 빌드에서 플레이할 수 있습니다.
