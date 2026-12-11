# Teams 공유방 백업 대장

Teams 공유방에서 이 리포로 받은 파일과 날짜를 적는다. 다음 백업 때 이 표와 Teams 목록을 비교해 바뀐 파일은 바꾸고, 없는 파일은 복사한다. 절차는 `CLAUDE.md` 5절.

- Teams 원본 : 26SM 팀 > [M26027_모비루스_모듈형 자율농작업 로봇 개발](https://treezeeng.sharepoint.com/:f:/s/26SM/IgC1PheeNU2IRo-kBRXEWSl0AZk1sss-MD0o2bxg2V0Z8-8?e=acysx0)
- 받는 범위 : 공유방 전체, `2000_프로젝트 개발/` 제외 (개발 리포 [M26027_MOBILUS_Agribot](https://github.com/VC-TREEZE/M26027_MOBILUS_Agribot) `Doc/teams-sync.md`)
- 리포 위치 : `teams/` (Git), 큰 파일은 `artifacts/teams/<YYYYMMDD>/` (Drive)

## 1. 백업 이력

최신을 위에 둔다.

| 백업일 | 작업자 | Teams 목록 얻은 방법 | 새 파일 | 바뀜 | 같음 | Teams에서 없어짐 | 받지 않음 | 커밋 | 비고 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| (아직 없음) | | | | | | | | | |

- Teams 목록 얻은 방법 : `OneDrive 동기화` 또는 `웹 zip + SharePoint 목록`

## 2. 파일 목록

경로 순서로 둔다. 행을 지우지 않고 상태를 바꾼다.

| Teams 경로 | 보관 | 리포 · Drive 경로 | Teams 수정일 | Teams 수정자 | 크기 (byte) | SHA-256 (앞 12자리) | 마지막 백업일 | 상태 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |

- 보관 : `Git` / `artifacts` / `받지 않음`
- 상태 : `새 파일` / `바뀜` / `같음` / `Teams에서 없어짐 (yymmdd 확인)` / `개인정보 포함, 보관 안 함`
- Teams 수정일은 `YYYY-MM-DD HH:MM` (SharePoint 표시 기준)
