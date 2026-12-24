# Git 정리

> 명령 뒤의 `#` 설명은 PowerShell과 Git Bash에서는 주석이지만, cmd에서는 명령의 일부로 들어간다. cmd를 쓸 때는 `#` 앞까지만 복사한다.

## 1. 용어

| 용어 | 뜻 |
|---|---|
| Working Directory (워킹 트리) | 파일을 수정 · 추가 · 삭제하는 실제 작업 공간 |
| Index (Staging Area) | 커밋할 변경사항을 모아 두는 임시 공간. `git add`로 올리며, **여기에 올라간 내용만 커밋된다** |
| Repository | 커밋된 파일과 변경 기록이 저장되는 곳. `.git` 폴더 안에 있다 |
| HEAD | 현재 작업 중인 브랜치나 커밋을 가리키는 포인터. 지금 내가 있는 위치다 |

![워킹 디렉토리의 파일이 git add로 스테이징 영역에 올라가고, git commit으로 로컬 레포지토리에 저장되는 흐름](<images/git_영역.png>)

<br>

## 2. 저장소 관리

**로컬 폴더를 새 GitHub 레포에 올리기**

```bash
git init -b main                # 저장소 생성, 브랜치 이름은 main
git add .                       # 모든 파일 스테이징
git commit -m "첫 커밋"          # 커밋이 하나도 없으면 push가 실패한다
git remote add origin 레포주소   # GitHub 레포 연결
git push -u origin main         # 업로드
```

- `-b main` 없이 `git init`만 하면 브랜치가 `master`로 만들어질 수 있다. 이미 만들었다면 `git branch -M main`으로 이름을 바꾼다

**GitHub 레포를 내 컴퓨터로 가져오기**

```bash
git clone 레포주소   # git init + git remote add + git fetch + git checkout을 한 번에 한다
```

**패키지 목록 (requirements.txt)**

```bash
pip freeze > requirements.txt                 # 만들기
pip list --format=freeze > requirements.txt   # 만들기, conda 환경에서 pip freeze가 로컬 경로(@ file:///)를 남길 때
pip install -r requirements.txt               # 설치
```

<br>

## 3. 브랜치 관리

**만들기 · 이동 · 삭제**

```bash
git branch 브랜치명                # 생성
git switch -c 브랜치명             # 생성하고 바로 이동
git switch 브랜치명                # 이동
git push -u origin 브랜치명        # 원격에 등록. 첫 push에 -u를 붙이면 다음부터 git push만 써도 된다

git branch -d 브랜치명             # 로컬 브랜치 삭제
git push origin --delete 브랜치명  # 원격 브랜치 삭제

git fetch                         # 원격의 변경사항을 받아 와 확인한다. 내 파일은 바뀌지 않는다
```

**합치기 (merge)**

```bash
git switch main        # 합쳐질 브랜치로 이동
git merge 브랜치명      # 현재 브랜치에 다른 브랜치를 합친다
git push origin main
```

**충돌 (conflict)**

두 브랜치가 같은 파일의 같은 부분을 다르게 고치면 merge가 멈춘다.

- 해결: 충돌한 부분을 고친 뒤 `git add`, `git commit`, `git push` 순서로 진행한다
- 취소: `git merge --abort`로 merge하기 전 상태로 돌아간다 ([참고 글](https://cosmosproject.tistory.com/270))

**Gitflow**

브랜치를 역할별로 나눠 쓰는 방법론이다. 수시로 배포하는 CI/CD에는 잘 맞지 않는다.

| 브랜치 | 역할 |
|---|---|
| main | 배포된 버전 |
| develop | main에서 갈라져 나온 개발용 브랜치 |
| feature | develop에서 갈라져 나와 기능 하나를 개발하는 브랜치. 끝나면 develop에 합친다 |
| release | main에 바로 배포하지 않고 먼저 테스트하는 브랜치. 끝나면 main과 develop에 모두 합친다 |
| hotfix | 배포된 main에서 버그를 찾았을 때 고치는 브랜치. 끝나면 main과 develop에 모두 합친다 |

```mermaid
gitGraph
    commit id: "첫 배포" tag: "v0.9"
    branch develop order: 3
    commit id: "개발 시작"
    branch feature/guild order: 4
    commit id: "guild 개발"
    checkout develop
    branch feature/friend order: 5
    commit id: "friend 개발"
    checkout develop
    merge feature/guild id: "guild 완료"
    merge feature/friend id: "friend 완료"
    branch release order: 2
    commit id: "배포 전 테스트"
    checkout main
    merge release id: "배포" tag: "v1.0"
    checkout develop
    merge release id: "release 반영"
    checkout main
    branch hotfix order: 1
    commit id: "버그 수정"
    checkout main
    merge hotfix id: "수정 배포" tag: "v1.0.1"
    checkout develop
    merge hotfix id: "hotfix 반영"
```

<br>

## 4. 파일 관리

**이름 변경 · 삭제**

```bash
git mv 기존이름 새이름   # 이름 변경
git rm 파일이름          # 워킹 디렉토리와 스테이징 영역에서 모두 제거
git clean -n            # 추적하지 않는 파일 중 지워질 목록만 보기
git clean -f            # 실제로 제거. 되돌릴 수 없으니 -n으로 먼저 확인한다
```

**커밋하고 올리기**

```bash
git add 파일이나폴더
git commit -m "커밋 메시지"   # cmd에서는 작은따옴표가 통하지 않으니 큰따옴표를 쓴다
git push origin 브랜치명
```

**되돌리기**

```bash
# add 취소
git restore --staged 파일이나폴더   # 스테이징만 취소하고 수정한 내용은 그대로 둔다

# 커밋 취소 (push하기 전)
git commit --amend         # 직전 커밋의 메시지를 고치거나, 빠뜨린 파일을 add한 뒤 합친다
git reset --soft HEAD~1    # 커밋만 취소. 변경 내용은 스테이징에 남는다
git reset --mixed HEAD~1   # 커밋과 스테이징 취소. 변경 내용은 파일에 남는다
git reset --hard HEAD~1    # 커밋, 스테이징, 파일 수정까지 모두 취소. 작업하던 내용도 사라진다

# push한 뒤 취소 (순서대로)
git log --oneline          # 취소할 커밋의 해시 확인
git revert 커밋해시         # 기록은 남겨 두고, 그 커밋의 변경만 되돌리는 새 커밋을 만든다
git push origin 브랜치명    # 원격에 반영
```

- revert 예시: A ➡️ B(실수) ➡️ C ➡️ D(B를 되돌림)
- `HEAD~1`은 `HEAD^`와 같은 뜻이다. cmd에서는 `^`가 특수 문자라 `HEAD^`가 제대로 전달되지 않는다

**상태 조회**

```bash
git status                       # 현재 상태 (-s 짧게, -sb 브랜치 이름까지)
git log                          # 커밋 기록 (j/k로 위아래 이동, q로 종료)
git log --all --oneline          # 모든 브랜치의 커밋을 한 줄씩
git log --all --oneline --graph  # 그래프로
git ls-files                     # Git이 추적하는 파일 목록 (하위 폴더 포함)
```

<br>
