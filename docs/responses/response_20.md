# 평가 항목 20 — 의미 없는 커밋 메시지 개선

| 구분 | 심화 시나리오 |
|------|---------------|
| **평가 기준** | 팀원이 실수로 "의미없는 커밋 메시지"를 여러 개 push했다면, 협업 중단 없이 개선하는 방법을 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

커밋 메시지 품질 문제를 **협업을 깨지 않고** 고치는 방법을 상황별로 설명할 수 있는지 평가합니다. push 여부·브랜치 공유 여부에 따라 답이 달라져야 합니다.

---

## 상세 설명

### "의미없는 메시지" 예시 (과제 명세)

| 유형 | 예시 |
|------|------|
| 대상 불명 | `update`, `fix`, `wip`, `final` |
| 구체성 없음 | `bug fix`, `edit file` |

### 상황별 개선 방법

#### Case 1 — 아직 push하지 않은 로컬 커밋

```bash
# 마지막 1개만
git commit --amend -m "feat: add slugify to string_utils"

# 여러 개 정리 (개인 feature 브랜치, 팀 미공유)
git reset --soft HEAD~3
# 의미 있는 단위로 다시 commit
```

- **협업 영향 없음** — 아직 원격에 없음
- `amend` / `reset --soft` 적극 사용

#### Case 2 — push했지만 본인 feature 브랜치만 사용 중

- 팀원이 아직 그 브랜치를 pull하지 않았다면:
  - `rebase -i` 또는 `reset --soft` 후 **force push with lease**
  - **반드시** 팀에 "히스토리 rewrite 예정" 사전 공지
- 이미 다른 사람이 그 브랜치를 base로 작업 중이면 → Case 3

#### Case 3 — push했고 다른 팀원이 이미 pull/기반 작업

- **히스토리 rewrite 금지** (협업 중단·충돌 위험)
- 이후 커밋부터 메시지 컨벤션 준수
- 필요 시 **문서·PR 설명**으로 맥락 보완
- `main`에 잘못 merge된 경우 → `revert` 후 올바른 PR (극단적 상황)

#### Case 4 — 이미 main에 merge됨

- `main`에서 `reset` + force push **하지 않음**
- 다음 PR부터 메시지 개선
- (보너스) 개인 feature에서만 `rebase -i` squash/reword
- 심각한 민감 정보 포함 시 → revert + 수정 PR

---

## 모범 답변 예시

> push 전이면 `git commit --amend`나 `reset --soft HEAD~N`으로 메시지를 고치고, 의미 있는 단위로 다시 커밋합니다. 우리 팀은 Conventional Commits(`feat:`, `docs:`)를 씁니다.
>
> feature 브랜치에만 push했고 아무도 안 쓰는 상태면 `rebase -i`로 reword/squash 후 `push --force-with-lease`할 수 있지만, **팀에 먼저 알립니다**. 이미 다른 팀원이 pull했다면 rewrite 대신 **앞으로 메시지를 지키고** PR 본문 What/Why/How로 맥락을 보완합니다.
>
> `main`에 merge된 뒤에는 `revert`로 되돌리거나, 협업 중단을 막기 위해 히스토리 rewrite는 하지 않습니다. `amend`/`reset`은 로컬·sandbox, `revert`는 공유 `main`에 쓴다는 구분이 핵심입니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | push 전/후, 타인 pull 여부, main merge 여부별 대응 구분 |
| **부분** | amend만 언급, push 후·main 경우 누락 |
| **미충족** | main에 force push로 일괄 수정 제안 |

---

## 증빙·교차 확인

- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §2 커밋 컨벤션
- [`docs/troubleshooting-log.md`](../troubleshooting-log.md) amend·reset·revert 시나리오
- [`docs/subject_korean.md`](../subject_korean.md) §4.5

---

## 관련 문서

- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §2
- [`docs/troubleshooting-log.md`](../troubleshooting-log.md)
