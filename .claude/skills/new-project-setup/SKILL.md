---
name: new-project-setup
description: 새 프로젝트를 시작할 때 사용. 현재 작업 폴더에 프로젝트 이름으로 하위 폴더 생성, git 초기화, GitHub 원격 저장소 생성·연결, README.md·.gitignore 생성을 한 번에 한다.
---

# 새 프로젝트 기본 설정

1. 사용자에게 프로젝트 이름을 입력받는다. 이름이 올 때까지 다음 단계로 가지 않는다.
2. 실행 전에 만들 폴더의 전체 경로(`<현재 작업 디렉토리>/<프로젝트 이름>`), GitHub 저장소 이름과 공개 범위, 생성할 파일(`README.md`, `.gitignore`)을 보여 주고 사용자의 "예"를 받는다. "예"를 받기 전에는 아무것도 만들지 않는다.
3. 현재 작업 디렉토리 밑에 프로젝트 이름으로 폴더를 만들고 그 폴더로 이동한다. 같은 이름의 폴더가 이미 있으면 중단하고 알린다.
4. `git init -b main`으로 새 저장소를 만든다.
5. `gh repo create <프로젝트 이름> --public --source=. --remote=origin`으로 같은 이름의 GitHub 원격 저장소를 만들어 연결한다. 기본은 public이고, 사용자가 private을 요청할 때만 `--private`을 쓴다.
6. `README.md`(`# <프로젝트 이름>`)와 `.gitignore`(node_modules, .env, 로그, OS·에디터 파일)를 만든다. 이미 있으면 덮어쓰지 않는다.
7. 폴더 경로, `git remote -v` 결과, GitHub 저장소 URL을 보고한다.


# 하지 말 것

* `git add`, `git commit`, `git push`는 하지 않는다.
* 기존 폴더·파일·저장소를 삭제하거나 덮어쓰지 않는다.
