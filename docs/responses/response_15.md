# 평가 항목 15 — PR + 승인 병합의 이유

| 구분 | 개념 설명 · GitHub Flow 핵심 원칙 |
|------|----------------------------------|
| **평가 기준** | `main`에 직접 push하지 않고 PR + 승인으로 병합하는 이유(품질 / 책임 / 추적성)를 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

Branch Protection과 PR 워크플로우가 **형식이 아니라 목적**을 갖는지 — 품질·책임·추적성 측면에서 설명할 수 있는지 평가합니다.

---

## 상세 설명

### 직접 push vs PR + 승인

| 방식 | 특징 |
|------|------|
| `main` 직접 push | 빠르지만 검토·기록·합의 없이 반영 가능 |
| PR + approve + merge | 변경 검토, 대화 기록, 승인자 명시 |

### 세 가지 관점

#### 1. 품질 (Quality)

- 리뷰어가 변경 의도·부작용·문서 일치를 검증
- CI·smoke test를 merge 전에 실행 가능
- "LGTM만"이 아닌 구체 코멘트로 결함 조기 발견

#### 2. 책임 (Accountability)

- **누가 approve했는지** GitHub에 남음
- 문제 발생 시 PR·리뷰 타임라인으로 원인 추적
- 본인 PR 본인 approve 방지로 최소 2인 눈 원칙

#### 3. 추적성 (Traceability)

- PR 본문(What/Why/How) + 연결 Issue
- diff·코멘트·커밋이 **하나의 단위**로 보존
- `git log`의 "Merge pull request #N"으로 변경 맥락 복원

---

## 모범 답변 예시

> `main`에 직접 push하면 변경이 **검토 없이** 들어가 품질을 보장하기 어렵습니다. PR을 쓰면 What/Why/How와 diff를 팀이 함께 보고, approve 전에 리뷰·smoke test를 거칩니다.
>
> approve 기록은 **누가 승인했는지** 책임을 남깁니다. 우리 팀은 Branch Protection으로 approve 1명을 필수로 했습니다.
>
> PR 단위로 merge하면 Issue·코멘트·커밋이 묶여 **추적성**이 좋아집니다. 나중에 "왜 이 import가 바뀌었지?" 같은 질문에 PR #10을 열면 답할 수 있습니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 품질·책임·추적성 **각각** 구체 설명 |
| **부분** | 한두 가지 관점만 언급 |
| **미충족** | "규칙이라서"만 답변 |

---

## 증빙·교차 확인

- Branch Protection 설정 (항목 2)
- merged PR의 approve 기록
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3, §4

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.2, §4.6
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md)
