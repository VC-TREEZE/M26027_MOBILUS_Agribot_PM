# CLAUDE.md (M26027_MOBILUS_Agribot_PM)

> Teams 백업 : Chrome 다운로드 폴더(기본 `%USERPROFILE%\Downloads`)와 이 레포 `_teams_backup\`에 `M26027_PM_Teams백업_*.md` 중 `분류 완료`가 아닌 기록 파일이 있으면 알리고 분류를 이어서 할지 묻는다 (docs/teams-backup/README.md 3절).

## 1. Teams 공유방 백업

Teams 폴더 파일을 **웹(Chrome)에서 그 PC 다운로드 폴더로 받고**, **VS Code가 이 레포 `_teams_backup\<백업ID>\`로 옮겨 vc-admin (`AGENTS.md`, `README.md` "어디에 무엇을 두나") 규정으로 분류**한다. 절차 : [docs/teams-backup/README.md](docs/teams-backup/README.md)

- 사용자가 "다운받은 Teams 백업 파일을 규정에 따라 분류·정리해줘"라고 하면 절차서 3절을 한다 : `git pull` → 다운로드 폴더에서 `M26027_PM_Teams백업_*.md`를 찾고, 기록 파일에 적힌 파일과 zip만 `_teams_backup\<백업ID>\`로 옮긴 뒤 → 확인 → 분류. 기록 파일에 없는 다운로드 폴더 파일은 건드리지 않는다.
- 다운로드는 Teams에 로그인한 웹 브라우저(Claude in Chrome)에서만 한다. VS Code에서 다운로드를 요청받으면 받지 말고 웹 단계를 안내한다.
- 같은 이름 : 다른 파일 `_<Teams 상위 폴더명>`, 새 버전 `_<수정일 yymmdd>`로 둘 다 남김.
- Teams 쪽 파일과 PC·레포의 `없어짐` 파일은 지우지 않는다. history.md는 VS Code 단계에서만 고친다.
- Teams 백업 커밋 작성자 : 이름 = 이 PC의 `git config user.name`, 메일 = `treeze.vc@gmail.com` (`git -c user.email=treeze.vc@gmail.com commit …`, Git 설정은 바꾸지 않음).
