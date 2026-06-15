# 평가 항목 4 — 팀원별 PR 병합 기여

| 구분 | 필수 수행 · PR · 이슈 · 리뷰 |
|------|------------------------------|
| **평가 기준** | 팀원별로 PR 2개 이상이 병합되어 있고, 팀원별 PR 링크를 `SUBMISSION.md`에서 확인할 수 있는가? |

---

## 이 항목이 확인하는 것

팀 협업에서 **모든 팀원이 실질적으로 코드/문서 기여**를 했는지, 그리고 제출 인덱스에서 한눈에 검증할 수 있는지 확인합니다.

---

## 상세 설명

### 최소 기준

| 항목 | 팀원별 최소 |
|------|------------|
| 생성·병합된 PR | **2개 이상** |
| PR 링크 정리 | `SUBMISSION.md`에 명시 |

### "병합된 PR"의 의미

- PR 상태가 **Merged**여야 한다 (Open·Closed만으로는 부족).
- Squash merge, merge commit, rebase merge 모두 인정.
- 문서 PR(`docs/*`), 기능 PR(`feature/*`) 모두 기여로 인정.

### SUBMISSION.md의 역할

제출 인덱스는 평가자가 팀 전체 산출물을 빠르게 검증하는 **목차**입니다. 팀원별 PR 링크가 없으면 GitHub 전체를 수동 탐색해야 하므로 필수입니다.

---

## 충족 기준 (체크리스트)

- [ ] **전원**이 merged PR 2개 이상을 보유
- [ ] `SUBMISSION.md`에 팀원별 PR 링크 테이블 또는 목록 존재
- [ ] 링크가 실제 GitHub PR로 연결되고 Merged 상태
- [ ] PR 작성자(author)가 해당 팀원 계정과 일치

---

## 증빙 방법

| 확인 위치 | 확인 내용 |
|-----------|-----------|
| `SUBMISSION.md` → 멤버별 기여 | 팀원별 merged PR 링크 |
| GitHub Pull requests (merged) | Author별 PR 수 |
| PR 상세 페이지 | Merged 배지, 작성자, 변경 파일 |

### 본 프로젝트 예시

`SUBMISSION.md` 멤버별 기여 테이블:

| 팀원 | 머지된 PR (2+) |
|------|----------------|
| 팀원1 | [PR #6](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/6), [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) |
| 팀원2 | [PR #8](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/8), [PR #12](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/12) |
| 팀원3 | [PR #5](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/5), [PR #10](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10) |

---

## 흔한 실수

- 한 명이 여러 PR을 대신 올리고 author만 바꿈 (실제 기여와 불일치)
- Open 상태 PR만 2개 이상 — **merge** 기준 미충족
- `SUBMISSION.md`에 PR 번호만 있고 링크·담당자 매핑이 없음
- 문서 PR을 제외하고 코드 PR만 요구한다고 오해 (문서 PR도 인정)

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.6
- [`SUBMISSION.md`](../../SUBMISSION.md)
