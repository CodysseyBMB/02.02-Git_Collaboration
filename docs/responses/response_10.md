# 평가 항목 10 — PR 본문 What / Why / How 규칙

| 구분 | 개념 설명 · 워크플로우 · 운영 규칙 |
|------|-----------------------------------|
| **평가 기준** | PR 본문에 What / Why / How와 이슈 연동 정보를 일관되게 남기기 위해 어떤 규칙·도구(템플릿 등)를 썼는지 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

PR이 **형식적으로만** 열리는 것이 아니라, 팀이 **일관된 작성 규칙**을 정하고 도구로 강제·유도했는지, 그 이유를 설명할 수 있는지 평가합니다.

---

## 상세 설명

### PR 본문 최소 항목

| 항목 | 내용 |
|------|------|
| **What** | 무엇을 변경했는가 (파일, 함수, 문서) |
| **Why** | 왜 필요한가 (이슈, Phase 목표, 충돌 재현 목적) |
| **How** | 어떻게 검증했는가 (명령, 테스트, 확인한 링크) |
| **이슈 연동** | `Closes #N` / `Fixes #N` |

### 팀이 쓸 수 있는 규칙·도구

| 방법 | 설명 |
|------|------|
| `CONTRIBUTING.md` 템플릿 | PR 본문 마크다운 예시를 문서화 |
| `.github/pull_request_template.md` | PR 생성 시 자동 삽입 |
| 리뷰 체크리스트 | 리뷰어가 What/Why/How 누락 시 요청 |
| 팀 합의 | "이슈 번호 없으면 approve 안 함" 등 |

---

## 모범 답변 예시

> PR 본문은 `docs/CONTRIBUTING.md` §3에 정한 템플릿을 따릅니다. What에는 변경 파일과 요약, Why에는 Phase 목표나 이슈 맥락, How에는 실행한 명령·smoke test 결과를 적습니다. 마지막에 `Closes #N`으로 이슈를 연결합니다.
>
> 일관성을 위해 팀원 모두 같은 섹션 제목(`## What`, `## Why`, `## How`)을 사용하고, 리뷰 시 본문이 비어 있으면 merge 전에 보완을 요청합니다. 충돌 기록 PR처럼 문서 목적이 있는 PR은 Why에 "비자명 충돌 재현" 같은 목적을 명시해 리뷰어가 의도를 이해하게 했습니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 규칙·도구 이름 + 각 섹션 역할 + 실제 PR 예시 연결 |
| **부분** | What/Why/How 의미는 알지만 팀 규칙·도구 설명 없음 |
| **미충족** | PR 본문 구조를 설명하지 못함 |

---

## 증빙·교차 확인

- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3 PR 본문 규칙
- 실제 merged PR 본문 (예: [PR #16](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/16))
- `.github/pull_request_template.md` 존재 여부 (선택)

---

## 흔한 실수

- 제목만 쓰고 본문이 비어 있음
- `Closes #N`만 있고 What/Why/How 없음
- 팀마다 PR 형식이 제각각인데 "규칙이 있다"고만 주장

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.6
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3
- [`docs/pr-body-docs-conflict-resolution.md`](../pr-body-docs-conflict-resolution.md)
