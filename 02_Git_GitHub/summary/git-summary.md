# 오늘 배운 Git 기초 정리 (2026-12-21)

## 1. 기본 흐름

```
작업 폴더  --git add-->  스테이징 영역  --git commit-->  로컬 저장소  --git push-->  GitHub
```

| 명령어 | 하는 일 |
|---|---|
| `git init` | 현재 폴더를 git 저장소로 만듦 |
| `git status` | 바뀐 파일, 스테이징된 파일 확인 |
| `git add <파일>` / `git add .` | 커밋할 변경을 스테이징 영역에 올림 |
| `git commit -m "메시지"` | 스테이징된 변경을 하나의 버전으로 저장 |
| `git log --oneline` | 커밋 기록을 한 줄씩 보기 |

## 2. 실습에서 만든 커밋

```
ee25d42 docs: .gitignore 내용 추가
eac1bab 자기소개 파일 추가
38e4afa 테스트 파일 수정
6067382 테스트 파일 추가   ← 첫 커밋
```

- 파일 추가, 수정, 새 파일 추가를 각각 따로 커밋함
- 커밋 메시지 앞에 `docs:` 같은 말머리를 붙이는 방식도 써 봄 (Conventional Commits)

## 3. GitHub에 올리기 (원격 저장소)

```bash
git branch -M main                       # 브랜치 이름을 main으로
git remote add origin <저장소 URL>        # 원격 저장소 연결
git push -u origin main                  # 처음 push (-u: 다음부터 git push만 써도 됨)
```

- `git remote -v`로 연결된 원격 저장소 확인
- 지금 상태: `main`이 `origin/main`과 같음 (모두 push됨)

## 4. .gitignore — git이 무시할 파일

```
test.md
*.csv        # 확장자가 .csv인 모든 파일
data/        # data 폴더 전체
private.txt
local.env    # 비밀번호, API 키 같은 정보는 절대 올리지 않기
```

**⚠️ 오늘 발견한 점:** `test.md`는 `.gitignore`에 적었는데도 git이 계속 추적함.
→ `.gitignore`는 **아직 추적하지 않는 파일**에만 적용됨. 이미 커밋한 파일을 추적에서 빼려면:

```bash
git rm --cached test.md    # 저장소에서만 빼고, 내 컴퓨터의 파일은 그대로 둠
git commit -m "chore: test.md 추적 해제"
```

## 5. 한 줄 요약

> 수정하고 → `add` → `commit` → `push`. 올리면 안 되는 파일은 **커밋하기 전에** `.gitignore`에 적어 둔다.
