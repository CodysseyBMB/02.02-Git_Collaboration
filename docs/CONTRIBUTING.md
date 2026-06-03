# 협업 가이드 (CONTRIBUTING)

팀 Git Workflow 미션의 브랜치·커밋·PR·리뷰·충돌 처리 규칙입니다.  
Phase 0에서는 섹션 뼈대만 두고, Phase 1 전후에 본문을 보강합니다.

---

## 1. 브랜치 네이밍

모든 작업은 `main`에서 직접 수정하지 않고 작업 단위 브랜치에서 진행한다.

기본 형식:

```text
feature/<issue번호>-<요약>
docs/<issue번호>-<요약>
sandbox/<실습명>
```

예시:

```text
feature/2-date-utils
feature/4-collection-utils
docs/20-final-submission
sandbox/reset-demo
```

- `feature/*`: 유틸 함수 구현, 리네임, 기능 개선 등 코드 변경 작업
- `docs/*`: 제출 정리, 충돌 기록, 트러블슈팅 기록 등 문서 작업
- `sandbox/*`: Git 명령 실습용 임시 브랜치. `main`에 머지하지 않는다.

브랜치명에는 가능하면 연결된 Issue 번호를 포함해 Issue → Branch → PR 흐름을 추적할 수 있게 한다.

---

## 2. 커밋 컨벤션 (Conventional Commits)

커밋 메시지는 Conventional Commits 형식을 사용한다.

기본 형식:

```text
<type>: <subject>
```

주요 타입:

| 타입 | 용도 | 예시 |
| ---- | ---- | ---- |
| `feat` | 기능 추가 | `feat: add collection_utils (chunk, unique)` |
| `fix` | 버그 수정·충돌 해결 | `fix: resolve string utils import conflict` |
| `docs` | 문서 작성·수정 | `docs: add git troubleshooting log` |
| `refactor` | 동작 변화 없는 구조 변경 | `refactor: rename text_utils module to string_utils` |
| `test` | 테스트 추가·수정 | `test: add utility smoke tests` |
| `chore` | 설정·스캐폴딩·기타 작업 | `chore: scaffold repo structure and collaboration docs` |

피해야 할 메시지:

```text
update
fix
wip
final
edit file
```

커밋 메시지만 보고도 무엇을 왜 바꿨는지 대략 파악할 수 있어야 한다.

---

## 3. PR 본문 규칙

PR은 반드시 Issue와 연결하고, 본문에 아래 항목을 포함한다.

```markdown
## What

무엇을 변경했는지 요약한다.

## Why

왜 이 변경이 필요한지 설명한다.

## How

어떻게 검증했는지 적는다.

Closes #이슈번호
```

PR 작성 규칙:

- `What`에는 변경 파일과 주요 변경 사항을 적는다.
- `Why`에는 Phase 목표, 과제 요구사항, 충돌 재현 목적 등 변경 이유를 적는다.
- `How`에는 실행한 명령, 확인한 문서, 테스트 결과를 적는다.
- Issue 자동 종료를 위해 `Closes #N` 또는 `Fixes #N`을 포함한다.
- 본인 PR은 최소 1명 이상의 리뷰와 approve를 받은 뒤 머지한다.
- `main`에는 직접 push하지 않고 PR을 통해서만 반영한다.

---

## 4. 코드 리뷰 규칙

리뷰는 단순 승인 절차가 아니라 변경 의도를 함께 검증하는 과정이다.

필수 규칙:

- 본인 PR은 본인이 approve하지 않는다.
- 리뷰어는 최소 1개 이상의 구체 코멘트를 남긴다.
- `LGTM`, `좋아요`만 단독으로 남기는 리뷰는 최소 품질 기준을 충족하지 않는다.
- 코멘트는 가능하면 파일명, 함수명, 라인, 동작 근거를 포함한다.
- 작성자는 리뷰에 답글을 달거나, 필요한 경우 추가 커밋으로 반영한다.
- 본인 PR에서 최소 1회 이상 리뷰 반영 경험을 남긴다.

좋은 리뷰 예시:

```markdown
`src/utils/__init__.py`의 import 경로 변경은 리네임 방향과 잘 맞습니다.

다만 기존에 `src.utils.text_utils`를 직접 import하는 코드가 있다면 깨질 수 있으니,
최종 모듈명을 `string_utils.py`로 유지할지 문서에 근거를 남기면 좋겠습니다.
```

리뷰 관점:

- 변경 이유가 PR 본문에 충분히 설명되었는가
- README 또는 문서가 코드 변경과 일치하는가
- import/export 경로가 깨지지 않는가
- 충돌 유발 목적이 있는 PR이라면 계획과 맞는가
- 트러블슈팅/충돌 기록은 재현 가능한가

---

## 5. 충돌 발생 시 기본 흐름

충돌이 발생하면 먼저 어떤 브랜치와 어떤 파일에서 충돌이 났는지 공유한다.

기본 절차:

```bash
git status
```

충돌 파일을 확인한 뒤 파일 안의 마커를 읽는다.

```text
 <<<<<<< HEAD
현재 기준 브랜치 내용
 =======
병합 또는 rebase 중인 브랜치 내용
 >>>>>>> branch-or-commit
```

해결 절차:

1. 충돌 파일을 열어 양쪽 변경의 의미를 확인한다.
2. 한쪽을 무조건 버리지 않고 최종 결과가 무엇이어야 하는지 팀과 합의한다.
3. 충돌 마커를 제거하고 최종 내용을 직접 편집한다.
4. 관련 import/export, README, 문서가 함께 맞는지 확인한다.
5. 해결한 파일을 staging한다.
6. rebase 중이면 `git rebase --continue`, merge 중이면 merge commit 또는 PR 커밋을 완료한다.
7. 필요한 smoke test를 실행한다.
8. `docs/conflict-resolution.md`에 발생 상황, 마커, 해결 근거, 결과 PR/커밋을 기록한다.

예시 명령:

```bash
git status
git add src/utils/__init__.py
git rebase --continue
```

충돌 기록에는 아래 항목을 남긴다.

- 발생 상황
- 관련 PR과 브랜치
- 충돌 파일
- 충돌 마커 캡처
- 마커 의미
- 해결 선택과 근거
- 해결 커밋 또는 PR 링크
- 작성자와 검토자

충돌 해결 후에는 `main`에서 다음과 같은 import smoke test를 실행해 공개 함수가 정상 노출되는지 확인한다.

```bash
python -c "from src.utils import slugify, truncate, word_count, days_between, to_iso, chunk, unique, format_currency, clamp; print('ok')"
```
