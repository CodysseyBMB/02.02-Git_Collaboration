# Git 트러블슈팅 기록 (troubleshooting-log.md)

Phase 4에서 전원이 실습하고, 아래 4개 시나리오별로 기록합니다.  
각 항목: **상황 → 실행 명령 → Before → After → 배운 점 → 작성자**

> 실습 브랜치: `sandbox/amend-demo`, `sandbox/reset-demo`, `sandbox/revert-demo`, `sandbox/stash-demo` (모두 `main`에서 분기, **`main`에 머지·push 하지 않음**)

## 팀원 · 시나리오 작성 분담

| 시나리오 | 팀원 | GitHub |
| -------- | ---- | ------ |
| 1 — `commit --amend` | 팀원1 | [@mulloc1](https://github.com/mulloc1) |
| 2 — `reset --soft` | 팀원2 | [@Wattamelon](https://github.com/Wattamelon) |
| 3 — `revert` | 팀원3 | [@yejibaek12](https://github.com/yejibaek12) |
| 4 — `stash` / `pop` | 팀원1 | [@mulloc1](https://github.com/mulloc1) |

> 각 시나리오 마지막 **작성자** 표는 아래와 동일한 형식으로 통일합니다.

---

## 시나리오 1 — 커밋 메시지 수정 (`git commit --amend`)

> 기록 작성 담당: 팀원1

### 상황

`feature` 작업 중 `feat: add slugfy`처럼 커밋 메시지 오타를 발견했다. 아직 **push 하지 않은** 로컬 커밋이므로, 새 커밋을 추가하지 않고 직전 커밋 메시지만 고치고 싶다.

### 실행 명령

```bash
git checkout -b sandbox/amend-demo main
echo demo > .sandbox-amend.txt
git add .sandbox-amend.txt
git commit -m "feat: add slugfy"

git log --oneline -3    # Before 캡처

git commit --amend -m "feat: add slugify"

git log --oneline -3    # After 캡처
```

### Before

```
5e1f9b0 feat: add slugfy
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
a41d7a2 feat: add word_count to text utils
```

### After

```
43970e3 feat: add slugify
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
a41d7a2 feat: add word_count to text utils
```

(`5e1f9b0` → `43970e3`로 **커밋 해시가 바뀜** — 히스토리 rewrite)

### 배운 점

- `amend`는 직전 커밋을 **덮어쓰기** 때문에 해시가 변경된다.
- **push 전** 로컬에서만 쓰는 것이 안전하다. 이미 원격에 올린 커밋에 amend하면 `push --force-with-lease`가 필요해 팀원과 충돌할 수 있다.
- `revert`·`reset`과 달리 “취소”가 아니라 “마지막 커밋 수정”에 가깝다.

### 작성자

| 항목 | 값 |
| ---- | -- |
| **팀원** | 팀원1 |
| **GitHub** | [@mulloc1](https://github.com/mulloc1) |
| **담당 시나리오** | 1 (`commit --amend`), 4 (`stash` / `pop`) |

---

## 시나리오 2 — 로컬 커밋 되돌리기 (`git reset --soft HEAD~1`)

> 기록 작성 담당: 팀원2

### 상황

`slugify`와 `truncate`를 한 커밋에 묶어 올렸는데, 리뷰 요청으로 **커밋을 둘로 나누고** 싶다. 아직 push 전이므로 `reset --soft`로 커밋만 취소하고 변경분은 staged 상태로 유지한다.

### 실행 명령

```bash
git checkout -b sandbox/reset-demo main
echo demo > .sandbox-reset.txt
git add .sandbox-reset.txt
git commit -m "feat: add slugify and truncate"

git log --oneline -3

git reset --soft HEAD~1
git status -s

git commit -m "feat: add slugify"
# 파일 추가 수정 후
git add .sandbox-reset.txt
git commit -m "feat: add truncate"

git log --oneline -4
```

### Before

```
f764328 feat: add slugify and truncate
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
a41d7a2 feat: add word_count to text utils
```

### After

```
ed44d7b feat: add truncate
4065c8c feat: add slugify
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
a41d7a2 feat: add word_count to text utils
```

`reset --soft` 직후 `git status -s`:

```
A  .sandbox-reset.txt
```

(변경분이 **staging area에 남음**)

### 배운 점

- `--soft`: 커밋만 제거, 변경은 **staged** 유지 → 커밋 분리·메시지 재작성에 적합.
- `--mixed`(기본): unstaged로 내림.
- `--hard`: 작업 트리까지 삭제(**협업·실습에서 지양**).
- push된 커밋을 팀과 맞추려면 `reset`보다 **`revert`**가 안전한 경우가 많다.

### 작성자

| 항목 | 값 |
| ---- | -- |
| **팀원** | 팀원2 |
| **GitHub** | [@Wattamelon](https://github.com/Wattamelon) |
| **담당 시나리오** | 2 (`reset --soft HEAD~1`) |

---

## 시나리오 3 — 원격 커밋 되돌리기 (`git revert <hash>`)

> 기록 작성 담당: 팀원3

### 상황

실수로 더미 파일을 커밋해 push했다고 가정한다. 히스토리를 rewrite하지 않고, **되돌리는 새 커밋**을 추가해 `main` 협업 흐름을 깨지 않게 한다.

### 실행 명령

```bash
git checkout -b sandbox/revert-demo main
echo buggy > .sandbox-revert.txt
git add .sandbox-revert.txt
git commit -m "fix: accidental demo file"

git log --oneline -4

BUGGY=$(git rev-parse HEAD)
git revert $BUGGY --no-edit

git log --oneline -4
```

### Before

```
394cb39 fix: accidental demo file
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
a41d7a2 feat: add word_count to text utils
23928ad Merge pull request #10 from CodysseyBMB/feature/5-rename-text
```

### After

```
785e5fe Revert "fix: accidental demo file"
394cb39 fix: accidental demo file
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
a41d7a2 feat: add word_count to text utils
```

(원본 커밋 `394cb39`는 남고, **Revert 커밋**이 그 위에 추가됨)

### 배운 점

- `revert`는 기존 커밋을 지우지 않고 **반대 변경을 담은 새 커밋**을 만든다 → 이미 push/머지된 `main`에 적합.
- `reset`은 로컬·push 전 정리에, `revert`는 **공유된 히스토리** 수정에 쓴다.
- merge 커밋을 revert할 때는 `-m 1` 등 부모 지정이 필요할 수 있다(본 실습은 일반 커밋만 대상).

### 작성자

| 항목 | 값 |
| ---- | -- |
| **팀원** | 팀원3 |
| **GitHub** | [@yejibaek12](https://github.com/yejibaek12) |
| **담당 시나리오** | 3 (`revert <hash>`) |

---

## 시나리오 4 — 작업 임시 보관 (`git stash` / `git stash pop`)

> 기록 작성 담당: 팀원1

### 상황

`README.md`를 수정하는 도중 긴급 hotfix 브랜치로 옮겨야 한다. 커밋하기엔 작업이 덜 끝났으므로 **WIP를 임시 보관**한다.

### 실행 명령

```bash
git checkout -b sandbox/stash-demo main
# README.md 일부 수정 (uncommitted)

git status -s

git stash push -m "WIP: slugify edge case"
git status -s

git checkout -b hotfix/quick-fix
# hotfix 작업 후 커밋 ...

git checkout sandbox/stash-demo
git stash pop
git status -s
```

### Before

```
 M README.md
```

### After

**`git stash` 직후** (working tree clean):

```
(출력 없음 — 수정 사항이 stash에 보관됨)
```

**`git stash pop` 직후** (WIP 복원):

```
 M README.md
```

### 배운 점

- `stash`는 **아직 커밋하지 않은 변경**을 잠깐 치워 두는 용도다. 브랜치 전환·긴급 수정에 유용하다.
- `pop`은 적용 후 stash 항목을 제거한다. 여러 stash는 `git stash list`로 관리한다.
- untracked 파일까지 넣으려면 `git stash push -u`를 사용한다.
- `reset`/`revert`는 **커밋 단위**, `stash`는 **작업 중인 파일 상태** 단위라 목적이 다르다.

### 작성자

| 항목 | 값 |
| ---- | -- |
| **팀원** | 팀원1 |
| **GitHub** | [@mulloc1](https://github.com/mulloc1) |
| **담당 시나리오** | 1 (`commit --amend`), 4 (`stash` / `pop`) |

---

## 명령 비교 요약

| 명령 | 대상 | push된 main에 쓰기 |
|------|------|-------------------|
| `commit --amend` | 직전 커밋 수정 | 비권장 (force push 필요) |
| `reset --soft` | 로컬 커밋 취소, 변경 유지 | 비권장 |
| `revert` | 특정 커밋의 변경 취소(새 커밋) | **권장** |
| `stash` / `pop` | 미커밋 WIP 보관·복원 | 해당 없음 (로컬 작업) |
