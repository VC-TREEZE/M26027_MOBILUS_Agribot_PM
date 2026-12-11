# Teams 공유방 백업 절차서 (M26027)

## 백업 설정

| 항목 | 값 |
| --- | --- |
| 과제 | M26027 모비루스 모듈형 자율농작업 로봇 개발 |
| 레포 | [VC-TREEZE/M26027_MOBILUS_Agribot_PM](https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot_PM) |
| 절차서 · 이력 | `docs/teams-backup/README.md`, `docs/teams-backup/history.md` |
| Teams 폴더 | 26SM 팀 > M26027_모비루스_모듈형 자율농작업 로봇 개발 ([열기](https://treezeeng.sharepoint.com/:f:/s/26SM/IgC1PheeNU2IRo-kBRXEWSl0AZk1sss-MD0o2bxg2V0Z8-8)) |
| SharePoint | 사이트 `/sites/26SM`, 폴더 `/sites/26SM/Shared Documents/M26027_모비루스_모듈형 자율농작업 로봇 개발` |
| 제외 폴더 | 2000_프로젝트 개발 (개발 레포 관리) |
| 받는 곳 | Chrome 기본 다운로드 폴더 → VS Code가 분류 시작 때 `<레포>\_teams_backup\<백업ID>\`로 옮김 (`.gitignore` · Drive 제외) |
| 기록 파일 | `M26027_PM_Teams백업_<백업ID>.md` |
| 분류 규정 | vc-admin (`AGENTS.md`, `README.md` "어디에 무엇을 두나"), 원본 `artifacts/` → Drive `github_gdrive/M26027_MOBILUS_Agribot_PM/artifacts/` |
| 만든 날 | 2026-12-11 (Teams 백업 초기 설정 v0.6) |

Teams 폴더 파일을 **웹(Chrome)에서 내 PC로 받고**, **VS Code에서 분류**한다. 웹 AI와 VS Code AI는 이 문서와 **백업 기록 파일**(4절)로 이어서 일한다.

## 1. 한눈에 보기

| 단계 | 누가 | 시작 | 하는 일 | 끝나면 |
| --- | --- | --- | --- | --- |
| 1 | 웹 AI (Claude in Chrome) | 사용자가 설정 패치를 주며 "백업 진행하자" | GitHub 최신 절차서 · 이력 읽기 → Teams 전체 목록 → 비교 → 용량 확인 → **기록 파일 먼저 저장** → 다운로드 | "VS Code에서 분류하세요" 안내 |
| 2 | VS Code AI (Claude Code) | 사용자가 "다운받은 Teams 백업 파일을 규정에 따라 분류·정리해줘" | **다운로드 폴더에서 기록 파일 찾기 → 적힌 파일 · zip을 `_teams_backup\<백업ID>\`로 옮기기** → 받은 파일 확인 → 압축 풀기 → 분류 → 이력 갱신 → 커밋 | 기록 파일 `분류 완료` |

- 백업ID : 웹 단계 시작 시각 `YYYYMMDD_HHMM` (KST). 시각은 KST `YYYY-MM-DD HH:MM:SS`, 크기는 바이트(정수). 화면 표시("2시간 전", "10.3 MB")는 쓰지 않는다.

## 2. 웹 단계 (Claude in Chrome)

다운로드는 **Teams에 로그인한 웹 브라우저에서만** 한다.

### 2.1 시작 · 환경 확인

1. 사용자가 준 설정 패치에서 **백업 설정** 표(레포 주소, 문서폴더, Teams 주소)를 읽는다.
2. Chrome에서 레포를 열어 main의 **최신** `docs/teams-backup/README.md`를 읽는다. 패치 안 내용과 다르면 **GitHub 최신을 따르고** 사용자에게 한 줄 알린다. GitHub 로그인이 안 돼 있으면 로그인을 요청한다.
3. **이번 백업 PC 확인** (백업마다. 여러 PC에서 백업할 수 있음) :
   > 이 PC에 분류할 VS Code와 `VC-TREEZE/M26027_MOBILUS_Agribot_PM` 레포가 있고, 그 레포에서 **`git pull`** 로 최신 이력을 받았나요? 레포가 없으면 먼저 `git clone https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot_PM` 하세요.
   - `git pull`을 하지 않았다고 하면 먼저 하게 한다. 비교는 GitHub main 최신 `history.md`로 하고, VS Code 단계도 같은 이력에서 이어서 해야 하기 때문이다.
   - 레포 경로는 묻지 않는다. 파일은 이 PC의 Chrome 기본 다운로드 폴더로 받고, VS Code가 옮긴다.
4. Teams 주소를 연다. 로그인 화면이면 멈추고 로그인을 요청한다(비밀번호는 AI가 넣지 않음). Teams에 로그인할 수 없는 곳에서 요청받았으면 진행하지 않고, Teams에 로그인한 Chrome에서 다시 요청하라고 안내한다.
5. Chrome 설정(`chrome://settings/downloads`)의 "다운로드 전에 각 파일의 저장 위치 확인"이 **꺼져** 있는지 사용자에게 확인받는다(켜져 있으면 파일마다 저장 창이 떠서 진행할 수 없음, AI는 바꿀 수 없음). 다운로드 위치는 바꾸지 않아도 된다.

### 2.2 지난 이력 읽기

1. GitHub `docs/teams-backup/history.md`(main 최신)를 읽는다.
2. 백업 이력 맨 위 행이 `분류 완료`가 아니면 지난 백업이 VS Code에서 처리되지 않은 것이다(다른 PC에서 진행 중일 수 있음, 그 행의 PC를 함께 알림). 먼저 그 PC에서 VS Code 단계를 끝낼지 묻는다.
3. 이력이 비어 있으면 첫 백업이다(모두 `새 파일`).

### 2.3 Teams 전체 목록

- `/sites/26SM/_api/web/GetFolderByServerRelativePath(decodedurl='<폴더 경로>')?$expand=Files/ModifiedBy,Folders`
- 시작 `/sites/26SM/Shared Documents/M26027_모비루스_모듈형 자율농작업 로봇 개발`, 하위 폴더 끝까지. `Forms`와 제외 폴더는 건너뛴다.
- 파일마다 : Teams 경로(시작 폴더 기준), 파일명, 수정일(`TimeLastModified` UTC → KST), 크기(`Length`), 수정자(`ModifiedBy.Title`). 빈 폴더도 한 행(파일명 `-`). 읽기 오류(권한 등)가 난 폴더는 `읽기 실패`로 적고 알린다.

### 2.4 비교 → 상태

history.md "Teams 전체 목록"과 **Teams 경로 + 파일명**으로 맞춘다.

| 상태 | 조건 | 받기 |
| --- | --- | --- |
| `새 파일` | 이력에 없음 | 받음 |
| `바뀜` | 수정일 또는 크기가 다름 | 받음 |
| `같음` | 수정일·크기 모두 같음 | 받지 않음 |
| `없어짐` | 이력에 있는데 Teams에 없음 (이름 변경·이동 포함) | 없음. PC·레포 파일은 지우지 않음 |
| `받지 않음` | `.loop`, `.url`, `.lnk`, `~$*`, `desktop.ini`, 빈 폴더 | 목록에만 적음 |

받을 것이 없으면(모두 `같음`) 다운로드 없이 결과만 알리고, 기록 파일은 VS Code에서 이력에 "변경 없음"으로 남기도록 저장한다.

### 2.5 용량 확인

받을 파일 수 · 합계 크기를 알리고 "zip과 푼 파일이 함께 생기므로 **약 2배** 여유가 다운로드 폴더 드라이브와 레포 드라이브에 필요합니다. 확인 후 진행이라고 답해 주세요"라고 묻는다. 답을 받은 뒤에만 진행한다. 부족하면 일부 폴더만 받을지 사용자가 정한다.

### 2.6 기록 파일 먼저 저장

다운로드 **전에** 기록 파일(4절)을 만들어 다운로드한다. 이름 `M26027_PM_Teams백업_<백업ID>.md`, 받을 행 `다운 요청`, 진행 상태 `웹 다운로드 요청`.

### 2.7 다운로드

- **최상위 폴더 단위로 나눠 받는다**(폴더마다 zip 하나). 받을 파일이 몇 개뿐이면 **파일 하나씩** 받는다.
- 브라우저 다운로드 허락은 사용자가 한다. 웹 AI는 다운로드가 끝났는지 알 수 없으므로 `다운완료`로 바꾸지 않는다.

### 2.8 마무리 안내

> 다운로드를 요청했습니다 (zip N개, 파일 N개, 약 N MB). Chrome 다운로드 목록(Ctrl+J)에서 모두 끝났는지 확인하신 뒤,
> **VS Code에서 `VC-TREEZE/M26027_MOBILUS_Agribot_PM`를 열고 "다운받은 Teams 백업 파일을 규정에 따라 분류·정리해줘"** 라고 요청하세요.
> 기록 파일 : 다운로드 폴더의 `M26027_PM_Teams백업_<백업ID>.md` (VS Code가 찾아서 레포로 옮깁니다)

## 3. VS Code 단계 (Claude Code)

### 3.1 다운로드 폴더에서 찾아 레포로 옮기기 (자동)

사용자가 분류를 요청하면 묻지 않고 아래를 먼저 한다. 옮기는 것은 **기록 파일에 적힌 것만**이다.

1. `git pull`로 최신 이력을 받는다(다른 PC에서 한 백업 반영). 충돌이 나면 멈추고 알린다.
2. **다운로드 폴더 정하기** : Chrome 설정 파일 `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Preferences`의 `download.default_directory`가 있으면 그 경로, 없으면 `%USERPROFILE%\Downloads`. (다른 Chrome 프로필을 쓰면 `Profile N` 폴더도 본다.)
3. **기록 파일 찾기** : 다운로드 폴더에서 `M26027_PM_Teams백업_*.md`(Chrome이 붙인 ` (1)` 포함) 중 진행 상태가 `분류 완료`가 아닌 것. 이 레포 `_teams_backup\` 아래에 이미 옮겨 둔 것도 본다.
   - 없으면 : 웹 단계가 아직이거나 다른 PC에서 받은 것이다. 알리고 멈춘다.
   - 여러 개면 : 오래된 백업ID부터 하나씩. 목록을 알린다.
   - 기록 파일의 비교 기준 커밋이 지금 `history.md`보다 오래됐으면(그 사이 다른 PC 백업이 있었음) 알리고 진행할지 묻는다.
4. **옮길 파일 고르기** (다운로드 폴더에서, 기록 파일의 웹 단계 시각 이후에 생긴 파일만) :
   - **zip** : `.zip` 중 안의 최상위 폴더 이름이 기록 파일 "받는 묶음"의 Teams 폴더와 같은 것. zip 이름은 SharePoint가 정하므로(`OneDrive_1_<날짜>.zip` 등) 이름으로 고르지 않는다.
   - **개별 파일** : 파일명이 기록 파일의 `다운 요청` 행과 같고(` (1)` 등 Chrome 번호는 무시) 크기(바이트)가 같은 것.
   - 고른 목록을 한 번 보여 준다. 기록 파일과 맞지 않거나 둘 이상이 같은 행에 맞는 파일은 옮기지 않고 알린다. **기록 파일에 없는 파일은 건드리지 않는다**(다운로드 폴더의 다른 파일 보호).
5. **옮기기** : `<레포>\_teams_backup\<백업ID>\`를 만들고 기록 파일과 고른 zip · 파일을 **이동**한다. 다른 드라이브면 복사 후 크기가 같은지 확인하고 원본을 지운다. 기록 파일 "받은 파일 이름" 칸에 원래 이름 → 옮긴 이름을 적는다.
   - `_teams_backup`은 `.gitignore`에 있어야 한다. 없으면 추가하고 알린다. 경로가 260자를 넘을 것 같으면 알린다.
6. 진행 상태 → `VS Code 확인 중`. 이어서 3.2.

### 3.2 받은 파일 확인

1. zip은 `7z t`로 검사하고 **zip 안 최상위 폴더 이름**으로 묶음을 맞춘다.
2. zip은 하나씩 풀어 분류한다.
3. `다운 요청` 행마다 파일이 있고 크기가 같으면 `다운완료`, 아니면 `다운 실패`(Chrome이 붙인 ` (1)`은 이름·크기로 맞춤).
4. `다운 실패`는 알리고, 웹 단계에서 그 파일만 다시 받게 한다. 나머지는 계속한다.

### 3.3 분류 (vc-admin (`AGENTS.md`, `README.md` "어디에 무엇을 두나"))

- 원본은 `artifacts/` → Drive `github_gdrive/M26027_MOBILUS_Agribot_PM/artifacts/`. **Git에는 md만**(목록·요약).
- 결재 서류는 `vc-admin 대상`으로 표시하고 알린다. 개인정보(계좌·카드·주민번호·집 주소)가 든 파일은 보관하지 않는다(`개인정보, 보관 안 함`).
- 규정에 자리가 없는 문서는 처음 한 번 사용자와 정해 6절 분류표에 적는다.
- **같은 이름** : 다른 파일 `_<Teams 상위 폴더명>`, 같은 파일의 새 버전(`바뀜`) `_<Teams 수정일 yymmdd>`(같은 날 또 바뀌면 `_<yymmdd_HHMM>`)으로 둘 다 남긴다. 태그와 최종 경로는 기록 파일 · history.md에 적는다.

### 3.4 이력 갱신 · 커밋

1. 기록 파일 칸을 채우고 `분류 완료`, 레포 `docs/teams-backup/runs/<백업ID>.md`로 복사.
2. history.md : 백업 이력 맨 위 한 행, Teams 전체 목록을 이번 스냅샷으로(`없어짐`은 남기고 상태만, `다운 실패`는 이전 값 유지).
3. 원본을 Drive에 올리고 확인(VC 공통 6절, 추가만). rclone이 없으면 올릴 경로만 안내. **받은 PC에만 있는 것이 없게** Git(md · 이력)과 Drive(원본)에 남긴다. 그래야 다른 PC에서도 이어서 백업할 수 있다.
4. 커밋 `yymmdd [작성] Teams 공유방 백업 <백업ID>`, 푸시. 작성자 : 이름 = 이 PC의 `git config user.name`(비어 있으면 사용자에게 물음), 메일 = `treeze.vc@gmail.com` (`git -c user.email=treeze.vc@gmail.com commit …`). 전역 · 레포 Git 설정은 바꾸지 않는다.
5. `_teams_backup`의 zip·푼 파일은 Drive 업로드 확인 전에는 지우지 않는다. 지울 때는 묻는다. `git add`에 `_teams_backup/` 아래 파일이 들어가지 않게 한다.

## 4. 백업 기록 파일 양식

```markdown
# M26027 Teams 백업 기록 <백업ID>

- 백업ID : YYYYMMDD_HHMM
- 웹 단계 : <일시 KST>, 작업자 <이름>, PC <PC 이름 또는 사용자가 알려 준 이름>
- 옮긴 곳 (VS Code) : <다운로드 폴더> → <레포 경로>\_teams_backup\<백업ID>\
- 진행 상태 : 웹 다운로드 요청 | VS Code 확인 중 | 분류 완료
- 비교 기준 : history.md 커밋 <해시> (첫 백업이면 "없음")
- 합계 : 전체 N · 새 파일 N · 바뀜 N · 같음 N · 없어짐 N · 받지 않음 N · 받을 크기 N byte
- 용량 확인 : 사용자 확인 <시각>

## 받는 묶음

| 묶음 | 받는 방법 | 들어 있는 Teams 폴더 | 받은 파일 이름 (VS Code) | 검사 (VS Code) |
| --- | --- | --- | --- | --- |

## 파일 목록 (Teams 전체 스냅샷)

| No | Teams 경로 | 파일명 | 수정일 (KST) | 크기 (byte) | 수정자 | 상태 | 다운상태 | 묶음 | 분류 경로 (VS Code) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

## 5. 지킬 것

- Teams 쪽 파일은 고치거나 지우거나 옮기지 않는다(읽기·받기만).
- PC·레포의 `없어짐` 파일은 지우지 않는다. 지우는 것은 사용자가 정할 때만.
- 받은 파일은 VS Code가 옮긴 뒤 레포 폴더 안(`_teams_backup`)에 있다. 분류 · Drive 업로드 전에는 레포 폴더를 지우거나 다시 클론하지 않는다.
- 한 프로젝트 백업은 한 번에 한 사람만 한다(이력 충돌 방지). 진행 중인 기록 파일이 있으면 먼저 끝낸다.
- 웹 AI는 비밀번호를 넣지 않고, 다운로드 허락과 Chrome 설정 변경은 사용자가 한다.

## 6. 분류표

| Teams 폴더 | 분류 폴더 | Git md | 정한 날 |
| --- | --- | --- | --- |
| 0000_고객 요구사항 및 계약/0100_고객요구사항 | `artifacts/requirements/` | [docs/requirements.md](../requirements.md) | 2026-12-11 |
| 0000_고객 요구사항 및 계약/0200_계약 및 행정 | `artifacts/contract/` | [docs/contract.md](../contract.md) | 2026-12-11 |
| 1000_프로젝트 관리/1100_관리 계획 | `artifacts/plan/` | [docs/plan.md](../plan.md) | 2026-12-11 |
| 1000_프로젝트 관리/1200_회의록 | `artifacts/meetings/` | [docs/meetings.md](../meetings.md) | 2026-12-11 |
| 3000_구매 관리/3100_구매 | `artifacts/purchase/` | [docs/purchase.md](../purchase.md) | 2026-12-11 |
