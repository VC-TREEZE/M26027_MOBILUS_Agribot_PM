# M26027 MOBILUS Agribot PM - AI 작업 지침

이 리포는 과제 M26027(모비루스 모듈형 자율농작업 로봇 개발)의 **PM·행정 리포**다.
서류, 행정, 계약·요구사항서, 매뉴얼, 회의록, 채팅 기록, 보고서를 관리한다. 펌웨어·코드는 개발 리포(6절)에 둔다.

> **세션 시작 시 먼저** 1절의 규칙 문서를 읽고, `docs/teams-sync.md` 백업 이력과 `git log --oneline -15`를 확인한 뒤 작업한다.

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
├─ teams/             Teams 공유방 사본 (Teams 폴더 구조 그대로, 2000_프로젝트 개발 제외) → 5절
├─ docs/
│  ├─ teams-sync.md   Teams 백업 대장 (백업 날짜, 파일별 Teams 수정일·크기·해시)
│  ├─ approvals.md    이 과제 결재 건 목록 (vc-admin 건 폴더 링크) → 3절
│  ├─ meetings/       회의록 (yymmdd_상대_주제.md)
│  ├─ chats/          채팅·메일 기록 정리 (yymmdd_상대_주제.md)
│  ├─ reports/        보고서 원본 md
│  ├─ worklogs/  revisions/  issues.md  decisions.md  artifacts.md   (VC 공통 7절, 필요할 때 만듦)
└─ artifacts/         Git 제외 → Drive github_gdrive/M26027_MOBILUS_Agribot_PM/artifacts/ (같은 경로)
```

- `teams/`는 Teams의 사본이라 직접 고치지 않는다. 내용을 정리·요약한 것은 `docs/` 아래 md로 쓴다.
- 직접 쓰는 문서 원본은 md로 쓰고, 워드·엑셀·한글 제출본은 md에서 만든다(VC 공통 3절). `_v2`, `_최종` 사본을 만들지 않는다.
- 폴더는 필요할 때 만든다. 빈 폴더를 미리 만들지 않는다.

## 3. 행정 문서 (vc-admin 규칙 적용)

- **개인정보** : 명함에 적히는 업무 연락처(이름, 직함, 회사 메일, 업무 전화)는 그대로 둔다. 계좌·카드·주민번호·집 주소는 md에 전체를 적지 않고 끝 4자리만 적는다. 그 값이 든 원본은 이 리포·`artifacts/`·Drive 어디에도 두지 않는다(vc-admin-private). Teams 사본(`teams/`)도 같다.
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
- 올리는 것 : md·텍스트, 작은 그림(장당 1MB 이하 권장), 10MB 이하 문서. 10MB 초과·CAD·영상은 `artifacts/` → Drive.
- `git add -A`를 쓰지 않고 고친 파일만 경로를 지정해 `git add` 한다. Teams 백업과 다른 문서 작업은 커밋을 나눈다.
- 한글 파일 이름이 깨져 보이면 `git config core.quotepath false`.

## 5. Teams 공유방 백업

Teams 프로젝트 공유방의 문서를 이 리포에 사본으로 두고, 언제 무엇을 받았는지 대장으로 관리한다.
**두 리포(PM · 개발)의 백업 절차는 같게 유지한다.** 한쪽을 고치면 다른 쪽도 같이 고친다.

| 항목 | 값 |
| --- | --- |
| Teams 원본 | 26SM 팀 > [M26027_모비루스_모듈형 자율농작업 로봇 개발](https://treezeeng.sharepoint.com/:f:/s/26SM/IgC1PheeNU2IRo-kBRXEWSl0AZk1sss-MD0o2bxg2V0Z8-8?e=acysx0) |
| 받는 범위 | 공유방 전체 (`0000_고객 요구사항 및 계약`, `1000_프로젝트 관리`, `3000_구매 관리`, `4000_품질 및 납품`, `5000_유지보수` 등). **`2000_프로젝트 개발/`은 제외** (개발 리포가 관리, 6절) |
| 리포 위치 | `teams/` (Teams 폴더 구조와 이름 그대로) |
| 대장 | `docs/teams-sync.md` |

### 5.1 규칙

- Teams가 원본이다. Teams 쪽 파일은 고치거나 지우거나 옮기지 않는다(읽기만).
- 보관 위치는 VC 공통 2절 순서로 파일마다 정한다.
  - 10MB 이하 문서·그림 → Git `teams/<Teams 경로>`
  - 10MB 초과, CAD(`.dwg` 등), 영상, 로그 → `artifacts/teams/<YYYYMMDD>/<Teams 경로>` → Drive 같은 경로 (추가만)
- 받지 않는 것 : `~$*`, `desktop.ini`, `Thumbs.db`, 바로가기(`*.url`, `*.lnk`), Loop 파일(`*.loop`, 내용이 클라우드에만 있음). 대장 목록에는 적고 보관 칸에 `받지 않음`.
- 개인정보(계좌·카드·주민번호·집 주소)가 든 파일은 받지 않고 대장에 `개인정보 포함, 보관 안 함`으로만 적는다(3절).
- 리포 전체 크기(`.git` 포함)가 1GB를 넘을 것 같으면 멈추고 알린다.

### 5.2 절차 (사용자가 "Teams 백업"을 요청할 때)

1. **Teams 목록 얻기** : 파일마다 Teams 경로, 수정한 날짜, 수정한 사람, 크기를 얻는다.
   - PC에 OneDrive 동기화 폴더(공유방에서 "OneDrive에 바로 가기 추가")가 있으면 그 폴더에서 읽는다. 수정 시각은 동기화 폴더 파일의 수정 시각을 쓴다.
   - 없으면 Teams(SharePoint) 웹에서 폴더를 내려받아(zip) 임시 폴더에 푼다(VC 공통 README 12.3 "Teams 파일" : `7z t`로 검사 후 풀기). zip 안의 수정 시각은 믿지 않고, SharePoint 목록의 "수정한 날짜 · 수정한 사람"을 쓴다(Claude in Chrome이 있으면 목록 페이지를 읽어 표로 만든다).
2. **대장과 비교** (복사 전) : `docs/teams-sync.md` 파일 목록과 경로별로 비교한다.
   - 대장에 없는 경로 → `새 파일`
   - Teams 수정일·크기가 대장과 같음 → `같음` (건너뜀)
   - 다름 → 받은 파일의 SHA-256을 대장 값과 비교한다. 다르면 `바뀜`, 같으면 `같음`(수정일만 갱신)
   - 대장에 있는데 Teams에 없음 → `Teams에서 없어짐`
3. **먼저 보고** : 새 파일 · 바뀜 · 같음 · 없어짐 개수와 크기를 사용자에게 알린다. 합계가 1GB를 넘거나 없어진 파일이 있으면 진행할지 묻는다.
4. **반영**
   - 새 파일 : 같은 경로로 복사한다.
   - 바뀜 : Git 보관 파일은 같은 이름으로 덮어쓴다(이전 판은 Git 이력에 남음). `artifacts` 보관 파일은 새 날짜 폴더에 추가하고 이전 날짜 폴더는 그대로 둔다.
   - Teams에서 없어짐 : 리포에서 지우지 않고 상태만 `Teams에서 없어짐 (yymmdd 확인)`으로 바꾼다. 지우는 것은 사용자가 정할 때만 한다.
5. **대장 갱신** : 파일 목록의 Teams 수정일 · 수정자 · 크기 · SHA-256(앞 12자리) · 마지막 백업일 · 상태를 고치고, 백업 이력 표 맨 위에 한 줄 추가한다.
6. **Drive** : `artifacts/`에 넣은 파일은 Drive에 올리고(VC 공통 6절, 추가만) `docs/artifacts.md` 데이터 표에 적는다. rclone이 없는 PC면 로컬에 두고 나중에 올려야 한다고 안내한다(VC 공통 AGENTS 10절).
7. **커밋** : `teams/`, 대장, README 최근 업데이트를 한 커밋에 넣는다. 제목 `yymmdd [작성] Teams 공유방 백업`, 본문에 새 파일 · 바뀜 · 없어짐 개수와 주요 파일. 다른 문서 작업과 섞지 않는다.

## 6. 관련 리포 (같은 과제 M26027)

두 리포는 같은 과제를 나눠 관리한다. 작업에 필요하면 서로의 내용을 읽는다.

| 리포 | 역할 | 주로 볼 것 |
| --- | --- | --- |
| [M26027_MOBILUS_Agribot_PM](https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot_PM) (이 리포) | PM·행정 : 계약·요구사항, 일정·관리, 구매, 품질·납품, 회의록·채팅 기록·보고서, Teams 공유방 사본(2000 제외) | `docs/`, `teams/`, `docs/teams-sync.md` |
| [M26027_MOBILUS_Agribot](https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot) | 개발 : 펌웨어(`FW/`), 설계 문서·DBC(`Doc/`), Claude 작업 이력(`Doc/claude/`), Teams `2000_프로젝트 개발` 사본 | `CLAUDE.md`, `Doc/`, `Doc/claude/261208_Claude_공통지침.md`(이력 목록·남은 일), `Doc/teams-sync.md` |

- 보고서·회의 자료에 개발 상태(기능, 통신 구조, 시험 결과, 남은 일)가 필요하면 개발 리포의 `Doc/`, `Doc/claude/` 이력, `README.md` 최근 업데이트를 읽는다.
- **읽는 방법** : 같은 상위 폴더에 클론이 있으면(`../M26027_MOBILUS_Agribot`) `git -C <경로> pull` 후 읽는다. 없으면 `gh repo clone VC-TREEZE/M26027_MOBILUS_Agribot`으로 같은 상위 폴더에 받는다. 몇 개만 볼 때는 `gh api repos/VC-TREEZE/M26027_MOBILUS_Agribot/contents/<경로>`.
- **다른 리포는 읽기만 한다.** 고칠 것이 보이면 사용자에게 알리고, 사용자가 원하면 그 리포에서 그 리포 지침대로 따로 커밋한다.
- 다른 리포 내용을 근거로 쓰면 리포 이름과 경로(가능하면 커밋 해시)를 함께 적는다.
