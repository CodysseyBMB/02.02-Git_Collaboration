# 평가 항목 2 — Branch Protection 및 PR 전용 병합

| 구분 | 필수 수행 · 저장소 및 브랜치 보호 |
|------|----------------------------------|
| **평가 기준** | `main` 브랜치에 Branch Protection이 설정되어 있고, 직접 push 없이 PR로만 병합되었는가? |

---

## 이 항목이 확인하는 것

GitHub Flow의 핵심 규칙인 **"main은 보호된 브랜치"** 가 실제로 적용되었는지 검증합니다. 설정만 해두고 우회하지 않았는지, 히스토리에서도 PR 경로로만 반영되었는지 함께 봅니다.

---

## 상세 설명

### Branch Protection Rule 최소 요구사항

`main` 브랜치에 아래 규칙이 설정되어야 합니다.

| 규칙 | 설정 값 | 목적 |
|------|---------|------|
| Restrict direct pushes | 활성화 | `main`에 직접 push 차단 |
| Require pull request before merging | 활성화 | PR 없이 병합 불가 |
| Require approvals | 최소 1명 | 리뷰·승인 절차 강제 |

### "PR로만 병합"의 의미

- 모든 `feature/*`, `docs/*` 브랜치 변경은 **Pull Request → Review → Merge** 경로로 `main`에 반영된다.
- `git push origin main`으로 로컬에서 직접 올리는 방식은 사용하지 않는다.
- Git 히스토리에서 `main`의 변경은 **Merge pull request #N** 형태의 merge commit 또는 squash merge로 나타난다.

### 설정 확인 경로 (GitHub)

```text
Repository → Settings → Branches → Branch protection rules → main
```

---

## 충족 기준 (체크리스트)

- [ ] `main`에 Branch protection rule이 존재한다
- [ ] 직접 push가 제한되어 있다
- [ ] PR + approve 없이 merge가 불가능하다
- [ ] `git log main` 또는 `SUBMISSION.md` 히스토리에서 **모든 main 반영이 PR merge**로 보인다

---

## 증빙 방법

| 확인 위치 | 확인 내용 |
|-----------|-----------|
| GitHub Settings → Branches | protection rule 스크린샷 또는 설정 설명 |
| `git log --oneline main` | `Merge pull request #N` 패턴 |
| `SUBMISSION.md` Git 히스토리 | PR merge 흐름 그래프 |
| PR 목록 | Squash/Merge commit이 `main`에만 반영 |

### 본 프로젝트 예시

`SUBMISSION.md`의 히스토리에서 모든 `main` 반영이 PR merge로 기록됩니다.

```text
db06d67 Merge pull request #18 from CodysseyBMB/docs/troubleshooting-log
fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
022bf18 Merge pull request #5 from CodysseyBMB/feature/3-number-utils
```

---

## 흔한 실수

- Branch Protection을 설정했지만 **Admin 계정으로 bypass**하여 직접 push
- protection rule에 approve 조건을 빠뜨림
- PR 없이 `main`에 force push한 흔적이 히스토리에 남음

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.2
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3 PR 본문 규칙
- [`SUBMISSION.md`](../../SUBMISSION.md) Git 히스토리 증빙
