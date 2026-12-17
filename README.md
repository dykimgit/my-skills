# my-skills

내가 AI에게 매번 반복해서 시키던 일을 Claude Code 스킬로 만들어 모아 둔 저장소입니다.

## new-project-setup

새 프로젝트를 시작할 때 폴더 생성, git 초기화, GitHub 원격 저장소 연결, 기본 파일 생성을 한 번에 처리하는 스킬입니다.

### 왜 만들었나 (불편 → 해결)

**불편**
새 프로젝트를 시작할 때마다 아래 일을 AI에게 같은 말로 다시 설명했습니다.

1. 현재 작업 디렉토리 밑에 프로젝트 이름으로 폴더 만들기
2. 그 폴더로 이동하기
3. `git init`으로 새 저장소 만들기
4. GitHub에 같은 이름의 저장소를 만들고 연결하기
5. README.md와 .gitignore 만들기

순서를 빠뜨리거나(예: 원격 저장소 연결 누락), 폴더 이름과 저장소 이름이 달라지는 실수도 생겼습니다.

**해결**
"새 프로젝트 만들어줘" 한마디면 스킬이 프로젝트 이름만 물어보고 위 과정을 정해진 순서대로 실행합니다.
- 폴더 이름과 GitHub 저장소 이름이 항상 같습니다.
- 실행 전에 경로와 저장소 이름을 보여 주고 "예"를 받은 뒤에만 만듭니다.
- 기본은 public이고, "private으로"라고 말하면 비공개로 만듭니다.
- 커밋과 push는 하지 않으므로, 첫 커밋은 내용을 확인한 뒤 직접 합니다.

### 설치 위치

이 저장소의 스킬 폴더를 스킬을 쓸 프로젝트의 `.claude/skills/` 아래에 복사합니다.

```
<내 프로젝트>/.claude/skills/new-project-setup/SKILL.md
```

모든 프로젝트에서 쓰려면 개인용 위치 `~/.claude/skills/new-project-setup/`에 복사합니다.

### 사전 준비

- `git` 설치
- GitHub CLI(`gh`) 설치와 로그인 (`gh auth login`)

### 호출 문장

새 대화에서 아래처럼 말하면 발동합니다.

- "새 프로젝트 만들어줘"
- "프로젝트 세팅해줘"
- "새 repo 시작하자"

### 동작 순서

1. 프로젝트 이름 입력받기
2. 만들 폴더 경로, 저장소 이름과 공개 범위, 생성 파일을 보여 주고 "예" 받기
3. 현재 작업 디렉토리 밑에 폴더 생성 후 이동
4. `git init -b main`
5. `gh repo create <이름> --public --source=. --remote=origin`
6. `README.md`, `.gitignore` 생성
7. 폴더 경로, `git remote -v`, 저장소 URL 보고

### 하지 않는 일

- `git add`, `git commit`, `git push`
- 기존 폴더, 파일, 저장소 삭제 또는 덮어쓰기

### 확인한 결과

프로젝트 이름 `skill-test-0001`로 호출해서 확인했습니다.

- 프로젝트 이름을 먼저 묻고, 폴더 경로와 저장소 이름·공개 범위를 보여 준 뒤 "예"를 받고 실행했습니다.
- `Day9/skill-test-0001/` 폴더가 만들어졌고 `git init -b main`이 실행되었습니다.
- GitHub에 같은 이름의 public 저장소가 만들어졌고 `origin`으로 연결되었습니다.

```
origin  https://github.com/dykimgit/skill-test-0001.git (fetch)
origin  https://github.com/dykimgit/skill-test-0001.git (push)
```

- `README.md`와 `.gitignore`가 생성되었고, `git status`에는 두 파일이 untracked(`??`)로만 보였습니다. 커밋과 push는 하지 않았습니다.

## 라이선스와 개인정보

인증 정보와 개인 데이터는 포함하지 않습니다. GitHub 로그인은 사용자가 `gh auth login`으로 직접 합니다.
