# 평가 항목 3 — 이슈–PR 연동 및 추적성


| 구분        | 필수 수행 · PR · 이슈 · 리뷰                         |
| --------- | -------------------------------------------- |
| **평가 기준** | 각 PR이 이슈와 연동되어 있으며(예: `Closes #n`), 추적 가능한가? |


---

## 이 항목이 확인하는 것

작업 단위가 **Issue → Branch → PR** 흐름으로 연결되어, "왜 이 변경이 생겼는가"를 GitHub에서 역추적할 수 있는지 확인합니다.

---

## 상세 설명

### 이슈–PR 연동이란?

1. 작업 시작 전 **GitHub Issue**를 생성해 목적·범위를 기록한다.
2. 브랜치명에 이슈 번호를 포함한다 (예: `feature/2-date-utils`).
3. PR 본문에 `**Closes #N`** 또는 `**Fixes #N**` 키워드를 넣어 merge 시 이슈가 자동 종료되게 한다.

### 자동 종료 키워드


| 키워드            | 동작                            |
| -------------- | ----------------------------- |
| `Closes #12`   | PR merge 시 Issue #12 자동 close |
| `Fixes #12`    | 동일                            |
| `Resolves #12` | 동일                            |


PR 본문이 아닌 **커밋 메시지**에만 있어도 동작하지만, 팀 규칙상 PR 본문에 명시하는 것을 권장합니다.

### 추적 가능한 상태

- Issue 페이지에서 **Linked pull requests** 확인 가능
- PR 페이지에서 연결된 Issue 확인 가능
- `SUBMISSION.md`에서 팀원별 Issue/PR 매핑 확인 가능

---

## 충족 기준 (체크리스트)

- [ ] 주요 PR마다 대응하는 Issue가 존재한다
- [ ] PR 본문에 `Closes #N` / `Fixes #N`이 포함되어 있다
- [ ] merge된 PR의 Issue가 **Closed** 상태이다
- [ ] 브랜치명·PR 제목에서 작업 단위를 유추할 수 있다

---

## 증빙 방법


| 확인 위치                  | 확인 내용                        |
| ---------------------- | ---------------------------- |
| GitHub Issues 탭        | Closed 이슈와 연결 PR             |
| 각 PR 본문                | `Closes #N` 문구, What/Why/How |
| `docs/CONTRIBUTING.md` | PR 본문 템플릿 규칙                 |
| `SUBMISSION.md`        | Phase별 Issue·PR 링크           |


### 본 프로젝트 예시

- Phase 4 트러블슈팅: [Issue #17](https://github.com/CodysseyBMB/02.02-Git_Collaboration/issues/17) → [PR #18](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/18)
- Phase 5 최종 제출: [Issue #20](https://github.com/CodysseyBMB/02.02-Git_Collaboration/issues/20)

`CONTRIBUTING.md` PR 템플릿:

```markdown
## What
...

## Why
...

## How
...

Closes #이슈번호
```

---

## 흔한 실수

- Issue 없이 PR만 생성
- `Closes #N`을 PR 제목에만 쓰고 본문에는 누락 (동작은 할 수 있으나 팀 규칙·가독성 저하)
- 여러 이슈를 한 PR에서 처리했지만 연동 키워드 누락
- fork PR 등으로 이슈 자동 close가 동작하지 않는 설정

---

## 관련 문서

- `[docs/subject_korean.md](../subject_korean.md)` §4.4
- `[docs/CONTRIBUTING.md](../CONTRIBUTING.md)` §3
- `[SUBMISSION.md](../../SUBMISSION.md)`

