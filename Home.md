### feature 브랜치 작업 흐름

관련 이슈를 생성한다. 이슈의 내용은 작업해야 하는 목록을 체크리스트 형식으로 작성한다.

```markdown
### 작업목록
- [ ] 작업1
- [ ] 작업2

### 참고자료
- [참고자료1](url)
- [참고자료2](url)
```

작업 브랜치를 `develop` 브랜치에서 분기한다. 만약 터미널 상에서 작업한다면, 분기하기 전 로컬의 `develop` 브랜치을 최신화시킨 후 분기한다.

```bash
git checkout -b feature/new-feature develop
```

작업 후 커밋 규칙에 따라 커밋 메시지를 작성한다.

```bash
git add .
git commit -m "feat: xxxx 기능 추가 (#5)"
```

- 커밋 메시지 양식 : *`commit-type: commit-message (#issue-number)`*
- 커밋 타입
    
    
    | 타입명 | 내용 |
    | --- | --- |
    | feat | 새로운 기능 |
    | fix | 버그 수정 |
    | build | 빌드 관련 파일 수정 / 모듈 설치 또는 삭제 |
    | chore | 그 외 자잘한 수정 |
    | ci | ci 관련 설정 수정 |
    | docs | 문서 수정 |
    | style | 코드 스타일 혹은 포맷 |
    | refactor | 코드 리팩토링 |
    | test | 테스트 코드 수정 |
    | perf | 성능 개선 |

example:

```bash
git commit -m "fix: 로그인 시 홈 화면으로 리다이렉션 되지 않는 현상 수정 (#13)"
```

작업 브랜치를 `develop` 브랜치에 `rebase` 한다.

```bash
git checkout develop
git pull origin develop
git checkout feature/new-feature
git rebase develop
```

`rebase` 도중 conflict 가 난다면 코드 작성자와 논의 후 코드를 수정하고 `rebase` 를 계속 진행한다

```bash
# 코드 수정 후...
git add .
git rebase --continue
```

로컬 작업 브랜치의 내용을 원격 브랜치에 pull 하기 전 `ESlint` 를 실행하고 오류를 수정한다.

```bash
yarn lint
```

로컬 작업 브랜치의 내용을 원격 브랜치에 `pull` 한다.

```bash
git pull origin feature/new-feature
```

작업이 모두 끝나면 리뷰어를 지정하여 `develop` 브랜치로 `merge request` 를 보낸다.

> 머지 리퀘스트를 보내기 전, `yarn storybook` 과 `yarn dev` 로 실행이 잘 되는지, `yarn lint` 로 문법에 이상이 없는지 한번 더 꼼꼼히 체크한다.