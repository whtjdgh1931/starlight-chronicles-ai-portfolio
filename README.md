# Starlight Chronicles

**AI 활용 게임 개발 · 게임 QA**  |  조성호 · 개인 프로젝트 · Unity / C# · Windows

| 포트폴리오 | 주요 사례 | PDF | PowerPoint |
| --- | --- | --- | --- |
| [**AI 활용 게임 개발**](#ai-활용-사례) | 입력 지연 개선안 비교, 퀘스트 검사 도구 제작, 저장 오류 분석 | [보기 · 17쪽](docs/portfolio/Starlight_Chronicles_Portfolio.pdf) · [다운로드 · 8.0 MB](docs/portfolio/Starlight_Chronicles_Portfolio.pdf?raw=true) | [PPTX 17.0 MB · GIF 3개](docs/portfolio/Starlight_Chronicles_AI_Portfolio.pptx?raw=true) |
| [**게임 QA**](#게임-qa) | 저장 복원 오류 재현, 회피·피격 판정, 보스 체력 표시 동기화 | [보기 · 23쪽](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf) · [다운로드 · 7.3 MB](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf?raw=true) | [PPTX 11.2 MB · GIF 1개](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pptx?raw=true) |
| **QA 통합 보고서** | 결함 재현 절차, 수정 전후 비교, 검사 로그 | [보기 · 7쪽](docs/portfolio/Starlight_Chronicles_QA_Report.pdf) · [다운로드 · 1.8 MB](docs/portfolio/Starlight_Chronicles_QA_Report.pdf?raw=true) | — |

[AI 활용 사례](#ai-활용-사례) · [QA 검사 결과](#게임-qa) · [플레이 영상](https://youtu.be/G9FgYX6wWyw) · [Windows 빌드](#게임-실행) · [Unity 데모](#unity-데모-실행)

협동 보스전에서 참가자가 공격 키를 누르면 어떤 동작까지 먼저 보여 줘도 될까요? **AI 7–8쪽**에는 Codex와 나눈 대화와 기본 공격에만 준비 자세를 먼저 표시한 이유를 담았습니다.

**AI 13쪽**에서는 Codex로 만든 에디터 도구로 퀘스트 완료 조건을 재현합니다. **QA 9–10쪽**에서는 보상 지급 직후 저장이 실패했을 때 같은 보상을 두 번 받을 수 있는지 확인했습니다.

두 포트폴리오의 PDF를 내려받으면 2쪽 목차와 상단 메뉴에서 원하는 장으로 이동할 수 있습니다. GIF는 PowerPoint 슬라이드 쇼에서 재생됩니다.

<p align="center">
  <a href="https://youtu.be/G9FgYX6wWyw"><img src="docs/portfolio/Title.png" width="640" alt="Starlight Chronicles 타이틀 화면을 누르면 YouTube 플레이 영상이 열립니다"></a>
</p>

## 프로젝트 개요

몬스터를 사냥해 얻은 장비를 강화하고, 키운 캐릭터로 혼자 또는 다른 플레이어와 보스에 도전하는 Windows용 2D 횡스크롤 액션 RPG입니다. 메이플스토리의 이동과 성장 방식을 참고한 개인 프로젝트입니다.

- **개발 기간**　2026년 5–12월 · 현재 유지보수 중
- **개발 환경**　Unity 6000.4.8f1 · C# · Netcode for GameObjects · Lobby · Relay · Google Sheets
- **기획 자료**　[기획 요약](docs/GAME_DESIGN.md) · [GDD v4.1 통합본](docs/Project_Maple_Legacy_GDD_v4_1_Detailed.pdf) · [개정 부록](docs/Project_Maple_Legacy_GDD_v4_1_Amendment.md)
- **구현 자료**　[공개 C# 소스 300개](Source/Assets) · [코드 안내](docs/CODE_GUIDE.md) · [Unity 데모](#unity-데모-실행) · [외부 리소스](docs/THIRD_PARTY_RESOURCES.md)

## AI 활용 사례

### 협동 보스전에서 참가자 화면의 반응을 앞당긴 방법 · 4, 7–8쪽

참가자 화면에서 공격이 늦게 시작돼 Codex에 개선 방법을 물었습니다. Codex는 입력 직후 준비 자세를 보여 주자고 제안했습니다. 이동 중에 검기를 쏘면 화면 속 캐릭터의 위치와 서버가 정한 발사 지점이 어긋날 수 있어, **검기가 없는 기본 공격**에만 이 방식을 적용했습니다. 실제 공격과 피해는 서버가 판정합니다.

| 검토한 방법 | 적용 범위와 이유 |
| --- | --- |
| 공격 자세 먼저 표시 | 검기가 없는 [기본 공격의 준비 자세](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L733-L741)만 입력 직후 표시했습니다. |
| 위치 보간 시간 단축 | [참가자 본인의 캐릭터](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L228-L235)가 서버 위치를 더 빨리 따라가도록 보간 상한을 0.10초에서 [0.04초](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L64)로 낮췄습니다. |
| 이동 예측과 서버 보정 | 예측한 위치가 서버의 위치와 다를 때 두 위치를 다시 맞추는 처리가 필요해 보류했습니다. |

### 퀘스트 보상 조건을 재현하는 에디터 도구 · 13–14쪽

퀘스트를 검사할 때마다 달팽이 8마리를 사냥하는 과정을 줄이려고 Codex로 에디터 도구를 만들었습니다. ‘숲길의 첫걸음’을 수락하고 [게임의 처치 집계 함수](Source/Assets/01_Scripts/Debug/QuestValidation/Editor/QuestValidationRunner.cs#L566-L571)를 8번 호출하자 진행도는 **0/8에서 8/8**로 바뀌고 보상은 미수령 상태로 남았습니다.

보상 중복 지급 여부는 별도 자동 검사로 확인했습니다. 10골드를 저장하고 보상 7골드를 받은 직후 파일 쓰기를 한 번 막았습니다. 같은 보상을 다시 요청하자 지급이 거절됐고, [저장만 재시도](Source/Assets/01_Scripts/Debug/QuestValidation/Editor/QuestValidationRunner.cs#L729-L773)한 뒤 파일에 17골드와 수령 기록이 남았습니다.

### AI를 활용한 기획 검토와 전투 연출, 개발 도구 제작

| 포트폴리오 | AI로 진행한 작업 | 직접 확인한 내용 |
| --- | --- | --- |
| 5쪽 · 협동 보스전 입장 | 사냥터에서 착용한 장비가 접속 요청에 담기는 과정 추적 | [접속 요청과 저장에 같은 캐릭터 상태](Source/Assets/01_Scripts/Network/NetworkSessionController.cs#L665-L694)를 사용합니다. 장비와 레벨을 저장하지 못하면 접속 준비를 중단합니다. |
| 6쪽 · 레벨 상승 | 기획서의 경험치 이월 규칙과 구현 비교 | [레벨이 오를 때마다](Source/Assets/01_Scripts/Player/Stat/PlayerStat.cs#L227-L233) 초과 경험치의 [90%](Source/Assets/01_Scripts/Constants.cs#L81)를 이월합니다. 1레벨에서 경험치 300을 받는 예시에서는 3레벨에 도달하고 경험치 54가 남습니다. |
| 9–10쪽 · 보스 공격 | 베기 동작의 중간 자세를 생성하고, 부채꼴 공격을 따로 실행 | 베기 이미지를 6장에서 14장으로 늘린 뒤에도 동작 시작 0.3초 후에 한 번만 타격했습니다. 부채꼴 공격은 최종 예고선 5개와 투사체 5발의 방향이 일치했습니다. |
| 11쪽 · 배경 | 채도와 대비를 낮춘 산과 숲 이미지 생성 | 마을 미리보기에서 잔디 발판과 배경이 구분되는지 살폈습니다. |
| 12쪽 · 몬스터 탐지 | 추적 대상을 표시하는 디버깅 도구 구현 | 도구가 다시 탐색하지 않도록 [기존 탐지 범위와 현재 대상](Source/Assets/01_Scripts/Debug/MonsterDetectionDebugger.cs#L19-L62)만 읽어 Unity Scene 뷰에 표시했습니다. |

## 검증 기록

### 기본 공격과 이동 반응 · 8쪽

같은 PC에서 Unity Editor와 Player 2를 연결했습니다. 기본 공격은 세 번 모두 입력을 처리한 프레임에 준비 자세가 시작됐고, 서버는 입력 한 번당 공격을 한 번만 실행했습니다.

참가자 본인의 위치 보간 상한만 바꿔 중앙값을 비교했습니다. 설정별로 이동과 점프는 각각 3회, 위치 보간은 가로·세로 각 3회씩 총 6회 측정했습니다. 이동 반응은 **29 ms**, 점프 반응은 **13 ms** 빨라졌습니다.

| 측정 구간 | 상한 0.10초 | 상한 0.04초 |
| --- | ---: | ---: |
| 이동 입력 후 가로로 0.1유닛 이동할 때까지 | 127 ms | 98 ms |
| 점프 입력 후 세로로 0.1유닛 이동할 때까지 | 66 ms | 53 ms |
| 서버 위치 변경 후 이동 거리의 90%에 도달할 때까지 | 245.9 ms | 110.8 ms |

키보드와 모니터에서 발생하는 지연은 제외했습니다. 외부 네트워크 환경에서의 반응 시간은 별도 확인이 필요합니다.

### 같은 저장 데이터를 불러올 때마다 늘어난 최대 HP · 15–16쪽

장비가 없는 5레벨 캐릭터에 같은 저장 데이터를 반복해서 적용했습니다. 최대 HP가 저장 직전 **550**에서 2회차 복원 시 **950**, 3회차에는 **1,350**이 됐습니다. Codex로 계산 과정을 추적해 이전 복원에서 이미 반영한 성장분을 다시 더하는 부분을 찾았습니다.

[직업별 1레벨 능력치](Source/Assets/01_Scripts/Player/Stat/PlayerStat.cs#L317-L325)를 기준으로 성장분과 장비 효과를 한 번씩 더하도록 수정했습니다. 장비 미착용, 일반 장비 3부위, 3단계 강화 장비 3부위의 세 조건에서 2·3회차 복원 결과를 비교했고 **6건 모두 저장 직전 능력치와 일치**했습니다. 수정 후 로그에는 회차별 최대 HP 수치 없이 통과 여부만 기록됐습니다.

재현 절차와 장비별 비교 결과는 [QA 포트폴리오 5–8쪽](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf)과 [개발 중 검사 기록](docs/VERIFICATION.md)에서 확인할 수 있습니다.

## 게임 QA

[QA 포트폴리오 · PDF 23쪽](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf) · [PowerPoint 다운로드](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pptx?raw=true) · [통합 보고서 · PDF 7쪽](docs/portfolio/Starlight_Chronicles_QA_Report.pdf)

개인 프로젝트에서 저장 데이터를 다시 읽을 때의 능력치, 투사체의 피해 판정, 협동 보스전의 체력 표시를 검사했습니다. 보고서에는 각 문제를 재현한 조건과 수정 전후의 기록을 담았습니다.

| 검사 대상 | 관찰 결과와 판정 | QA 포트폴리오 | 통합 보고서 |
| --- | --- | --- | --- |
| 저장 데이터 반복 복원 | 같은 캐릭터에 저장 데이터를 반복 적용하자 최대 HP가 550에서 950, 1,350으로 늘었습니다. 수정 후 장비 조건 3가지에서 2·3회차를 비교한 6건 모두 저장 직전 능력치와 일치했습니다. | 5–8쪽 | 1–2쪽, 6쪽 |
| 부채꼴 공격 | 투사체 5발의 방향이 각각 마지막 예고선과 일치했습니다. 예고 중에는 HP가 유지됐고, 발사 0.504초 뒤 첫 충돌에서 HP가 줄었습니다. | 13–17쪽 | 3–4쪽, 7쪽 |
| 협동 보스전 체력 표시 | 방장 쪽에서만 보스 최대 HP를 낮추자 두 화면의 체력 비율이 달라졌습니다. [서버의 현재 HP와 최대 HP를 함께 반영](Source/Assets/01_Scripts/Network/NetworkBossController.cs#L334-L337)한 뒤, 화면이 안정된 5개 시점을 두 차례 비교했습니다. **10회 모두 비율과 막대 수가 일치**했습니다. | 18–21쪽 | 5쪽 |

### 부채꼴 공격의 피해 판정 · QA 15–16쪽

| 검사 방법 | 확인 조건 | 결과 |
| --- | --- | --- |
| 직접 플레이 · 16쪽 상단 | 투사체를 피한 경우와 맞은 경우를 서로 다른 공격에서 확인 | 회피 시 HP 2,430 유지 · 피격 시 2,040 → 1,933 (피해 107) |
| Unity 자동 검사 · 15쪽 | 캐릭터를 탄도 밖에 고정하고 투사체 5발이 생성돼 모두 회수될 때까지 관찰 | 충돌 0회 · HP 1,000 유지 |
| Codex 조작·촬영 · 16쪽 하단 | 1레벨 캐릭터로 보스와의 거리를 같게 맞춘 뒤 점프 회피와 제자리 피격을 각각 시연 | 회피 시 HP 1,000 유지 · 피격 시 1,000 → 888 (피해 112) |

16쪽 하단의 두 장면은 판정 방식을 보여 주기 위해 별도로 촬영했습니다. 수동 검사 결과에는 직접 플레이한 기록만 포함했습니다.

### 협동 보스전에서 두 화면을 비교한 시점

수정 후 재검사에서는 같은 PC에서 Unity Main Editor와 Player 2를 실행했습니다. 보스의 최대 HP를 방장 쪽은 500, 참가자 쪽은 2,000으로 설정했습니다. 아래는 각 시점에 화면이 안정된 뒤 읽은 값입니다.

| 화면 | 입장 | 방장 공격 | 참가자 공격 | 연속 공격 | 재접속 후 재입장 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 방장 | 100% | 83% | 65% | 30% | 100% |
| 참가자 | 100% | 83% | 65% | 30% | 100% |

방장 공격 직후의 HP는 412.5 / 500입니다. 게임에서 82.5%를 올림해 83%로 표시합니다. 외부망에서의 동작과 전송 직후 두 화면 사이의 지연은 측정하지 않았습니다.

## 핵심 게임 구현

[협동 입력과 서버 판정](01-coop-input.md) · [보스 공격 예고와 발사 경로](02-boss-telegraph.md) · [전투 보상 저장과 재시도](03-battle-result-save.md) · [클라이언트 개발 포트폴리오 · PDF 21쪽](https://github.com/whtjdgh1931/starlight-chronicles-code-samples/blob/main/docs/portfolio/Starlight_Chronicles_Client_Portfolio.pdf) · [세 프로젝트 통합 포트폴리오 · PDF 55쪽](https://github.com/whtjdgh1931/starlight-chronicles-code-samples/blob/main/docs/portfolio/Jo_Seongho_Combined_Portfolio.pdf)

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
