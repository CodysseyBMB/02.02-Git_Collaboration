# 평가 항목 22 — 리베이스의 장점과 협업 위험 (보너스)

| 구분 | 보너스 |
|------|--------|
| **평가 기준** | *(보너스 수행 시)* 왜 리베이스가 히스토리를 깨끗하게 만들지만 협업에서는 위험할 수 있는지 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

보너스 과제(`git rebase -i` 등)를 수행한 팀이, **리베이스의 이점과 협업 리스크**를 균형 있게 설명할 수 있는지 평가합니다. 보너스 미수행 팀은 이 항목 평가 대상이 아닙니다.

---

## 상세 설명

### 리베이스가 히스토리를 "깨끗하게" 만드는 이유

| 효과 | 설명 |
|------|------|
| **선형 히스토리** | merge commit 없이 한 줄 히스토리 |
| **squash / reword** | WIP·오타 커밋을 하나로 합치거나 메시지 정리 |
| **컨텍스트 정리** | PR merge 전 feature 브랜치만 다듬기 |

```bash
git rebase -i main
# pick → squash, reword 등
```

### 협업에서 위험한 이유

| 위험 | 설명 |
|------|------|
| **히스토리 rewrite** | 커밋 해시가 바뀜 → 이미 pull한 팀원과 불일치 |
| **force push 필요** | push된 브랜치 rebase 후 `push --force-with-lease` |
| **다중 작업자 브랜치** | 다른 사람이 같은 브랜치에 커밋하면 rebase로 **커밋 유실·중복** 위험 |
| **공유 main 금지** | `main` rebase는 전 팀 히스토리 붕괴 — **절대 금지** |
| **PR 추적 혼란** | rebase 후 force push하면 PR diff·리뷰 코멘트 라인이 어긋날 수 있음 |

### 안전하게 쓰는 범위 (보너스 가이드)

- **본인만 쓰는** `feature/*` 브랜치
- **아직 아무도 pull하지 않은** 원격 브랜치
- rebase 전·후 `git log` 문서화
- 팀에 rewrite **사전 공지**
- 공유·merge된 `main`은 **merge commit 또는 squash merge**로 통합

### merge vs rebase (협업 관점)

| 방식 | 협업 안전성 | 히스토리 |
|------|:-----------:|----------|
| merge | 높음 (해시 보존) | merge commit 생김 |
| rebase (공유 브랜치) | 낮음 | 깔끔하지만 rewrite |
| squash merge (GitHub) | 높음 | PR 단위 1커밋 |

---

## 모범 답변 예시

> `git rebase -i`로 feature 브랜치의 `wip`, `fix typo` 커밋을 squash하면 PR 전 히스토리가 읽기 쉬워집니다. rebase는 커밋을 **새로 쌓는** 방식이라 해시가 바뀝니다.
>
> 협업에서 위험한 이유는, 이미 제 브랜치를 pull한 팀원이 있다면 그들의 로컬 히스토리와 맞지 않고, force push 없이는 원격을 갱신할 수 없기 때문입니다. 같은 브랜치에 둘이 커밋하면 rebase로 **남의 커밋을 잃을 수** 있습니다. 그래서 **공유 main은 rebase하지 않고**, 본인 feature만 정리하며, rewrite 전 팀에 알립니다. `main` 통합은 GitHub의 squash merge처럼 히스토리를 보존하는 방식이 더 안전합니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 깨끗한 히스토리 이점 + rewrite·force push·공유 브랜치 위험 + 안전 사용 범위 |
| **부분** | "rebase가 깔끔하다"만 설명 |
| **미충족** | 협업 위험 설명 없음 또는 main rebase 권장 |

---

## 보너스 수행 시 증빙

- `git rebase -i` 전·후 `git log` 기록
- (선택) `.github/CODEOWNERS` 추가
- [`docs/subject_korean.md`](../subject_korean.md) §5 보너스 과제

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §5
- [`docs/troubleshooting-log.md`](../troubleshooting-log.md) — amend/reset과 대비
- [`docs/conflict-resolution.md`](../conflict-resolution.md) — PR #14 로컬 rebase 사례
