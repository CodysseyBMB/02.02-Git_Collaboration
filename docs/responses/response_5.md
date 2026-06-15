# 평가 항목 5 — 코드 리뷰 참여 및 반영

| 구분 | 필수 수행 · PR · 이슈 · 리뷰 |
|------|------------------------------|
| **평가 기준** | 팀원별로 리뷰 2개 이상이 존재하고, 각 팀원이 최소 1회는 본인 PR에서 리뷰를 반영했는가? |

---

## 이 항목이 확인하는 것

PR 기반 협업의 **양방향 참여**를 검증합니다. PR을 올리는 것(작성)과 남의 PR을 검토하는 것(리뷰)이 균형 있게 이루어졌는지, 리뷰가 실제로 반영되었는지 확인합니다.

---

## 상세 설명

### 팀원별 최소 기준

| 활동 | 최소 횟수 | 대상 |
|------|----------|------|
| 리뷰 작성 | **2회** | **본인 PR 제외** |
| 리뷰 반영 | **1회** | **본인 PR** |

### "리뷰 2개"의 의미

- GitHub PR의 **Files changed** 탭에서 남긴 Review 또는 Comment가 기록으로 남아야 한다.
- Approve만 누르고 코멘트가 없으면 품질 기준(항목 11)과 함께 볼 때 부족할 수 있다.
- 본 항목에서는 **리뷰 활동 자체의 존재**가 핵심이다.

### "리뷰 반영 1회"의 증빙

아래 중 하나 이상이 PR 타임라인에 남아 있으면 충족으로 본다.

| 증빙 유형 | 예시 |
|-----------|------|
| 추가 커밋 | 리뷰 후 `fix: address review comments` 커밋 |
| 코드 수정 | 리뷰 지적 라인이 변경됨 |
| 답글 | "반영했습니다" + 수정 설명 |
| Resolve conversation | GitHub conversation resolved |

---

## 충족 기준 (체크리스트)

- [ ] 각 팀원이 **타인 PR에 리뷰 2건 이상** 작성
- [ ] 각 팀원이 **본인 PR에서 리뷰 반영 1건 이상**
- [ ] `SUBMISSION.md`에 리뷰·반영 링크 정리 (권장)
- [ ] 본인 PR에 본인 approve만 있는 경우는 리뷰로 인정하지 않음

---

## 증빙 방법

| 확인 위치 | 확인 내용 |
|-----------|-----------|
| PR → Conversation / Files changed | 리뷰어, 코멘트, approve |
| PR 타임라인 | 리뷰 후 추가 커밋·답글 |
| `SUBMISSION.md` | 팀원별 리뷰·반영 PR 링크 |

### 본 프로젝트 예시

| 팀원 | 작성한 리뷰 (2+) | 본인 PR 반영 (1+) |
|------|------------------|-------------------|
| 팀원1 | PR #5, #12 | [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) spacing/style 반영 |
| 팀원2 | PR #10, #14 | [PR #12](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/12) collection_utils 반영 |
| 팀원3 | PR #8, #14 | [PR #10](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10) 리네임 경로 반영 |

---

## 흔한 실수

- 팀원이 서로 **LGTM만** 주고받음 (활동 수는 충족해도 품질 항목에서 감점 가능)
- 본인 PR에 본인이 approve
- 리뷰는 했지만 반영 기록이 PR에 없음 (오프라인만 논의)
- 한 명이 전원 분 리뷰를 대리 작성

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.6, §4.7
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §4
- [`SUBMISSION.md`](../../SUBMISSION.md)
