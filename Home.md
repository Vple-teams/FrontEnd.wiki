# Branch Strategy 

### `main`
- 항상 배포 가능한 최신 상태를 유지한 브랜치 

### `develop` 
- 개발 브랜치 
- main 브랜치로부터 생성하며 작업 완료 후 main 브랜치로 머지한다. 
- 네이밍 규칙 : develop/기능 이름 
- 예) : develop/login 

### `fix` 
- 버그 수정 브랜치 
- main 브랜치로부터 생성하며 작업 완료 후 main 브랜치로 머지한다. 

## Commit Convention 
### Type: 
- 예) : feat: commit message
- feat: 신규기능에 대한 커밋 
- fix : 버그 수정에 대한 커밋 
- refactor : 코드 리펙토링에 대한 커밋 
- test : 테스트 코드에 대한 커밋 
- chore : 설정 변경에 대한 커밋 

