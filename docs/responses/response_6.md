# 평가 항목 6 — 충돌 해결 기록 (비자명 포함)

| 구분 | 필수 수행 · 충돌 해결 · 트러블슈팅 |
|------|-------------------------------------|
| **평가 기준** | 충돌 해결 기록이 최소 2회 존재하며, 그 중 1회는 비자명 충돌 기준을 충족하는가? |

---

## 이 항목이 확인하는 것

팀이 **의도적·비의도적 merge/rebase 충돌**을 실제로 경험하고, 해결 과정을 문서·커밋·PR로 남겼는지 검증합니다. 단순히 "충돌이 났다"는 서술이 아니라 **재현 가능한 기록**이 있어야 합니다.

---

## 상세 설명

### 최소 요구사항

| 항목 | 횟수 |
|------|------|
| 충돌 해결 기록 | **2회 이상** |
| 그중 비자명 충돌 | **1회 이상** |

### 자명 vs 비자명 충돌

| 유형 | 설명 | 난이도 |
|------|------|--------|
| **자명** | 서로 다른 파일·다른 라인 수정 → Git이 자동 merge | 낮음 |
| **비자명** | 아래 기준 중 하나 이상 해당 | 높음 |

**비자명 충돌 기준** (과제 명세):

1. **같은 파일, 인접 hunk** — 같은 블록의 인접 라인을 서로 다르게 수정
2. **이동·삭제 vs 내용 수정** — 한쪽은 rename/delete, 다른 쪽은 같은 경로 수정

### 기록에 포함할 항목

`docs/conflict-resolution.md` 템플릿 기준:

- 발생 상황 (어떤 PR/브랜치가 겹쳤는가)
- 충돌 파일·마커 캡처
- 마커 의미 해석
- 해결 선택과 **근거** (어느 쪽을 왜 살렸/합쳤는가)
- 해결 커밋·PR 링크

---

## 충족 기준 (체크리스트)

- [ ] `docs/conflict-resolution.md`에 **2건 이상** 충돌 기록
- [ ] 최소 1건이 **비자명** 유형에 해당
- [ ] 각 기록에 마커·해결 근거·결과 PR/커밋 링크 존재
- [ ] Git 히스토리에 merge/rebase 충돌 해결 커밋 흔적 존재

---

## 증빙 방법

| 확인 위치 | 확인 내용 |
|-----------|-----------|
| `docs/conflict-resolution.md` | 충돌 A, B 기록 |
| 관련 PR | merge/rebase 커밋 |
| `git log` | `Merge branch 'main' into ...` 등 |

### 본 프로젝트 예시

**충돌 A — 인접 hunk** (`__init__.py` export 블록)

- PR #2·#3가 같은 export 블록 수정 → [PR #5](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/5) merge 시 충돌
- 해결: date·text·number import **모두 보존**
- 커밋: `4f64cd9`

**충돌 B — 비자명 (rename vs content edit)**

- PR #5: `text_utils` → `string_utils` 리네임
- PR #6: 구 `text_utils`에 `word_count` 추가
- Git이 **삭제 vs 수정**으로 인식 → 로컬 rebase로 해결
- 커밋: `a41d7a2` → [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) merge

---

## 흔한 실수

- 충돌 기록 1건만 작성
- 비자명 충돌 없이 서로 다른 파일만 수정한 사례만 기록
- 마커 캡처 없이 "충돌 났다고 해결함"만 서술
- 한쪽 변경을 무조건 버렸지만 **왜** 버렸는지 근거 없음

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.8
- [`docs/conflict-resolution.md`](../conflict-resolution.md)
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §5
- [`SUBMISSION.md`](../../SUBMISSION.md) Phase 3
