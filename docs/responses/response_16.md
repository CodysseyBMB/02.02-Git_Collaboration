# 평가 항목 16 — 이슈–PR 연동의 이유

| 구분 | 개념 설명 · GitHub Flow 핵심 원칙 |
|------|----------------------------------|
| **평가 기준** | 이슈–PR 연동을 하는 이유(추적성 / 커뮤니케이션 / 자동화)를 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

`Closes #N`이 **형식**이 아니라, 팀 커뮤니케이션과 워크플로우 자동화에 어떤 가치를 주는지 설명할 수 있는지 평가합니다.

---

## 상세 설명

### 이슈–PR 연동의 세 가지 이유

#### 1. 추적성 (Traceability)

- **왜** 이 작업이 시작됐는지 Issue에 기록
- **어떻게** 해결됐는지 PR diff·리뷰로 연결
- Issue ↔ PR 양방향 링크로 히스토리 복원

#### 2. 커뮤니케이션 (Communication)

- 작업 전 범위·담당·논의를 Issue에서 합의
- PR은 "구현 결과", Issue는 "요구·맥락" 역할 분리
- `SUBMISSION.md`와 함께 팀원별 기여를 한눈에 공유

#### 3. 자동화 (Automation)

- `Closes #N` / `Fixes #N` → merge 시 Issue **자동 close**
- 프로젝트 보드·마일스톤 진행률 자동 반영
- (확장) CI, 릴리스 노트, changelog 연동 기반

---

## 모범 답변 예시

> Issue는 **작업의 출발점**입니다. Phase 4 트러블슈팅은 Issue #17에 범위를 적고, PR #18에서 `Closes #17`로 연결해 merge 후 이슈가 자동으로 닫히게 했습니다.
>
> 추적성 측면에서 나중에 "트러블슈팅 문서는 왜 만들었지?"를 Issue에서 확인할 수 있습니다. 커뮤니케이션 측면에서 브랜치명 `docs/troubleshooting-log`와 이슈 번호를 맞춰 누가 무엇을 하는지 분명히 했습니다.
>
> 자동화는 merge 한 번으로 이슈 close와 보드 업데이트가 되어, 수동으로 이슈를 닫는 실수를 줄입니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 추적성·커뮤니케이션·자동화 각각 예시 포함 |
| **부분** | "이슈 닫기 편해서"만 설명 |
| **미충족** | 연동 이유 설명 불가 |

---

## 증빙·교차 확인

- Issue #17 → PR #18, Issue #20 → 최종 제출 PR
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3 `Closes #N`
- [`SUBMISSION.md`](../../SUBMISSION.md)

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.4
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3
