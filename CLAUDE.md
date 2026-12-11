# M26027 MOBILUS Agribot PM - AI 작업 지침

이 리포는 과제 M26027(모비루스 모듈형 자율농작업 로봇 개발)의 **PM·행정 리포**다.
서류, 행정, 계약·요구사항서, 매뉴얼, 회의록, 채팅 기록, 보고서를 관리한다. 펌웨어·코드는 개발 리포(6절)에 둔다.

> **세션 시작 시 먼저** 1절의 규칙 문서를 읽고, `git log --oneline -15`를 확인한다.
> 그리고 `%USERPROFILE%\Downloads\M26027_PM_Teams백업_*.md` 중 진행 상태가 `분류 완료`가 아닌 **Teams 백업 기록 파일**이 있는지 본다. 있으면 사용자에게 알리고 5절 VS Code 단계를 이어서 할지 묻는다.

## 1. 따르는 규칙

| 대상 | 규칙 | 읽을 것 |
| --- | --- | --- |
| 리포 전체 (파일 보관, 커밋, 관리 기록, Drive) | VC 공통 [vc-guidelines](https://github.com/VC-TREEZE/vc-guidelines) | `AGENTS.md`, `README.md` |
| 행정 문서 (개인정보, 결재, 원본 보관, 회사 양식) | VC 행정 [vc-admin](https://github.com/VC-TREEZE/vc-admin) | `AGENTS.md`, `README.md` "어디에 무엇을 두나" |

- 두 규칙이 다르면 행정 문서는 vc-admin, 그 밖은 vc-guidelines를 따른다. 이 파일에 따로 적은 것이 가장 먼저다.
- 규칙 리포가 같은 상위 폴더에 있으면 `git -C <경로> pull` 후 읽고, 없으면 GitHub에서 읽는다(`gh api repos/VC-TREEZE/<리포>/contents/<파일>`).

## 2. 폴더

```
M26027_MOBILUS_Agribot_PM/
├─ CLAUDE.md          이 지침
├─ README.md          리포 안내, 최근 업데이트
├─ docs/
│  ├─ teams-backup/   Teams 백업 절차서(README.md), 이력(history.md), 백업 기록(runs/) → 5절
│  ├─ approvals.md    이 과제 결재 건 목록 (vc-admin 건 폴더 링크) → 3절
│  ├─ meetings/       회의록 (yymmdd_상대_주제.md)
│  ├─ chats/          채팅·메일 기록 정리 (yymmdd_상대_주제.md)
│  ├─ reports/        보고서 원본 md
│  ├─ worklogs/  revisions/  issues.md  decisions.md  artifacts.md   (VC 공통 7절, 필요할 때 만듦)
└─ artifacts/         원본 파일(Teams에서 받은 파일 포함). Git 제외 → Drive github_gdrive/M26027_MOBILUS_Agribot_PM/artifacts/ (같은 경로)
```

- 원본 파일(pptx, xlsx, docx, pdf, 그림 등)은 `artifacts/`에 두고 Drive에 올린다. Git에는 md만 둔다(vc-admin 규정).
- 직접 쓰는 문서 원본은 md로 쓰고, 워드·엑셀·한글 제출본은 md에서 만든다(VC 공통 3절). `_v2`, `_최종` 사본을 만들지 않는다.
- 폴더는 필요할 때 만든다. 빈 폴더를 미리 만들지 않는다.

## 3. 행정 문서 (vc-admin 규칙 적용)

- **개인정보** : 명함에 적히는 업무 연락처(이름, 직함, 회사 메일, 업무 전화)는 그대로 둔다. 계좌·카드·주민번호·집 주소는 md에 전체를 적지 않고 끝 4자리만 적는다. 그 값이 든 원본은 이 리포·`artifacts/`·Drive 어디에도 두지 않는다(vc-admin-private). Teams에서 받은 파일도 같다(분류 경로에 `개인정보, 보관 안 함`).
- **인증 정보** : 개인 토큰·비밀번호는 넣지 않는다(vc-secrets).
- **결재 문서** (품의·검수·지출결의·출장·계약 등) : 팀 결재 대장이 vc-admin에 있으므로 건 폴더는 vc-admin `approvals/<폴더>/<yymmdd>_M26027_<내용>/`(README.md, case.yaml)에 만든다. 이 리포 `docs/approvals.md`에는 건 이름, 상태, vc-admin 링크만 적는다.
  - vc-admin을 고칠 권한·클론이 없으면 건 정보를 정리해 사용자에게 알린다. 이 리포에 결재 건 폴더를 따로 만들지 않는다.
  - 인사·개인 결재(휴가·경조금·채용 등)는 이 리포에 두지 않는다.
- **회사 양식** : vc-admin `forms/<업무>/`의 최신 판을 쓰고 `forms/common/GUIDE.md`와 업무별 GUIDE를 따른다.
- **상신 전 대조** : 금액(합계), 날짜·시간, 인원, 영수증 금액, 회사 기준(식대·일비·숙박)을 대조하고 결과를 건 README "점검" 절에 남긴다. 상태는 작성중 → 상신 → 승인 / 반려.
- **과제 보고서** : 사양·구성 값은 과업지시서 기준, 개조식, 확인 안 된 값은 `> [메모]`로(VC 공통 AGENTS 4절).

## 4. 커밋 · 푸시

- AI로 문서를 수정하거나 새로 만들면 작업을 마칠 때 커밋하고 `origin`에 푸시한다(따로 묻지 않음). 푸시 전 `git pull --rebase`, 충돌이 나면 푸시하지 않고 알린다.
- 커밋 작성자는 **이름 = 본인 이름, 메일 = 회사 메일**이다. 커밋 전에 `git config user.name`, `git config user.email`을 확인하고, 다르거나 비어 있으면 사용자에게 묻는다. GitHub 로그인은 개인 PC의 gh(`gh auth status`)에 본인 계정으로 한다.
- 메시지는 VC 공통 3.2절 : 제목 `yymmdd [구분] 변경 요약` (`[개발]` `[수정]` `[작성]`), 빈 줄, 본문 `-` 목록. 끝에 `Co-Authored-By:` 줄.
- 의미 있는 변경은 같은 커밋에서 `README.md` 맨 아래 "최근 업데이트"도 고친다(VC 공통 3.3절, 최근 20건).
- Git에 올리는 것 : md·텍스트, 문서에 넣는 작은 그림(장당 1MB 이하 권장). 원본 문서·Teams에서 받은 파일은 `artifacts/` → Drive(vc-admin 규정).
- `git add -A`를 쓰지 않고 고친 파일만 경로를 지정해 `git add` 한다. Teams 백업과 다른 문서 작업은 커밋을 나눈다.
- 한글 파일 이름이 깨져 보이면 `git config core.quotepath false`.

## 5. Teams 공유방 백업

Teams 공유방 파일을 **웹(Chrome)에서 내 PC로 받고**, **VS Code에서 vc-admin 규정으로 분류**한다.
전체 절차는 **[docs/teams-backup/README.md](docs/teams-backup/README.md)** 를 따른다. 이 절은 요점이다.

| 항목 | 값 |
| --- | --- |
| Teams 원본 | 26SM 팀 > [M26027_모비루스_모듈형 자율농작업 로봇 개발](https://treezeeng.sharepoint.com/:f:/s/26SM/IgC1PheeNU2IRo-kBRXEWSl0AZk1sss-MD0o2bxg2V0Z8-8?e=acysx0) |
| 받는 범위 | 공유방 전체. **`2000_프로젝트 개발/`은 제외** (개발 리포가 관리, 6절) |
| 이력 | `docs/teams-backup/history.md` (백업 이력 + Teams 전체 목록 : 경로·파일명·수정일·크기) |
| 웹 ↔ VS Code 소통 | 백업 기록 파일 `M26027_PM_Teams백업_<백업ID>.md` (`다운로드` 폴더 → 끝나면 `docs/teams-backup/runs/`) |

- **다운로드는 Teams에 로그인한 웹 브라우저(Claude in Chrome)에서만** 한다. VS Code 등 Teams에 로그인할 수 없는 곳에서 "Teams 백업"을 요청받으면 받지 말고, 같은 PC의 Chrome에서 Claude in Chrome을 켜고 Teams에 로그인한 뒤 웹 단계를 요청하라고 안내한다(절차서 2.1).
- **VS Code가 하는 일** : 기록 파일 확인 → 받은 파일 확인(`다운완료` / `다운 실패`) → zip 검사·하나씩 풀기 → vc-admin 규정으로 분류(원본 `artifacts/` → Drive, Git은 md) → history.md 갱신 → 커밋·푸시 (절차서 3절).
- 같은 이름 : 다른 파일이면 `_<Teams 상위 폴더명>`, 같은 파일의 새 버전(`바뀜`)이면 덮어쓰지 않고 `_<Teams 수정일 yymmdd>`를 붙여 둘 다 남긴다.
- Teams 쪽 파일과, 내 PC·리포의 `없어짐` 파일은 지우지 않는다.
- history.md는 VS Code 단계에서만 고친다. 웹 AI는 GitHub에서 읽기만 한다.

## 6. 관련 리포 (같은 과제 M26027)

두 리포는 같은 과제를 나눠 관리한다. 작업에 필요하면 서로의 내용을 읽는다.

| 리포 | 역할 | 주로 볼 것 |
| --- | --- | --- |
| [M26027_MOBILUS_Agribot_PM](https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot_PM) (이 리포) | PM·행정 : 계약·요구사항, 일정·관리, 구매, 품질·납품, 회의록·채팅 기록·보고서, Teams 공유방 백업(2000 제외) | `docs/`, `docs/teams-backup/history.md` |
| [M26027_MOBILUS_Agribot](https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot) | 개발 : 펌웨어(`FW/`), 설계 문서·DBC(`Doc/`), Claude 작업 이력(`Doc/claude/`), Teams `2000_프로젝트 개발` 백업 | `CLAUDE.md`, `Doc/`, `Doc/claude/261208_Claude_공통지침.md`(이력 목록·남은 일) |

- 보고서·회의 자료에 개발 상태(기능, 통신 구조, 시험 결과, 남은 일)가 필요하면 개발 리포의 `Doc/`, `Doc/claude/` 이력, `README.md` 최근 업데이트를 읽는다.
- **읽는 방법** : 같은 상위 폴더에 클론이 있으면(`../M26027_MOBILUS_Agribot`) `git -C <경로> pull` 후 읽는다. 없으면 `gh repo clone VC-TREEZE/M26027_MOBILUS_Agribot`으로 같은 상위 폴더에 받는다. 몇 개만 볼 때는 `gh api repos/VC-TREEZE/M26027_MOBILUS_Agribot/contents/<경로>`.
- **다른 리포는 읽기만 한다.** 고칠 것이 보이면 사용자에게 알리고, 사용자가 원하면 그 리포에서 그 리포 지침대로 따로 커밋한다.
- 다른 리포 내용을 근거로 쓰면 리포 이름과 경로(가능하면 커밋 해시)를 함께 적는다.
