# 평가 항목 21 — 반복 충돌 원인 분석과 예방

| 구분 | 심화 시나리오 |
|------|---------------|
| **평가 기준** | 충돌이 반복적으로 발생한다면(같은 파일 / 같은 영역), 원인 분석과 예방 방안을 제시할 수 있는가? |

---

## 이 항목이 확인하는 것

충돌을 **매번 수동 해결**하는 데 그치지 않고, 같은 파일·영역에서 반복되는 **구조적 원인**을 찾고 예방책을 제시할 수 있는지 평가합니다.

---

## 상세 설명

### 반복 충돌의 흔한 원인

| 원인 | 설명 | 본 프로젝트 예시 |
|------|------|------------------|
| **핫스팟 파일** | 여러 PR이 같은 파일을 수정 | `src/utils/__init__.py` export 블록 |
| **긴 생존 feature 브랜치** | `main`과 오래 갈라짐 | PR #6이 PR #5 머지 전 분기 |
| **동시 편집 조율 부족** | 누가 어떤 영역을 수정하는지 미공유 | Phase 1 export 블록 동시 수정 |
| **리네임·대규모 refactor와 기능 추가 병행** | 비자명 충돌 유발 | `text_utils`→`string_utils` + `word_count` |
| **머지 전 main 미반영** | 오래된 base로 작업 지속 | merge/rebase 전에 `main` 동기화 안 함 |

### 원인 분석 절차

1. **충돌 로그 수집** — `conflict-resolution.md`, PR, 파일 경로
2. **패턴 식별** — 같은 파일·같은 hunk·같은 팀원 조합?
3. **타임라인 복기** — 분기 시점, 머지 순서, 조율 문서 유무
4. **근본 원인 분류** — 프로세스 vs 기술 vs 조직

### 예방 방안

| 방안 | 내용 |
|------|------|
| **작업 조율** | Phase 시작 전 "누가 어떤 모듈·파일" 수정할지 문서화 ([`phase1-coordination.md`](../phase1-coordination.md)) |
| **작은 PR·자주 merge** | `main`과 base 차이 최소화 |
| **머지 전 동기화** | PR 올리기 전 `git merge main` 또는 rebase |
| **핫스팟 분리** | 공통 `__init__.py` 대신 모듈별 lazy import·자동 생성 검토 |
| **CODEOWNERS** | 핫스팟 파일 리뷰어 고정 (보너스) |
| **커뮤니케이션** | 리네임·삭제 작업은 Issue에 **선공지** |

---

## 모범 답변 예시

> `__init__.py`에서 충돌이 반복됐다면, 원인은 **여러 feature가 같은 export 블록을 동시에 수정**했고 PR #6처럼 **오래된 main에서 분기**한 브랜치가 리네임과 겹쳤기 때문입니다.
>
> 예방으로는 (1) Phase 시작 시 [`phase1-coordination.md`](../phase1-coordination.md)처럼 **담당 모듈·머지 순서**를 합의하고, (2) PR 전 **`main` 동기화**를 필수로 하며, (3) 리네임 같은 구조 변경은 Issue에 먼저 알리고 (4) 가능하면 PR을 **작게·자주** merge해 base drift를 줄입니다. 핫스팟은 CODEOWNERS로 리뷰 집중도를 높일 수 있습니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 구체 원인 2가지 이상 + 프로세스·기술 예방책 + 사례 연결 |
| **부분** | "소통을 잘하자"만 제시, 파일·타임라인 분석 없음 |
| **미충족** | 반복 충돌 원인·예방 설명 불가 |

---

## 증빙·교차 확인

- [`docs/conflict-resolution.md`](../conflict-resolution.md) 충돌 A·B
- [`docs/phase1-coordination.md`](../phase1-coordination.md)
- [`docs/plan.md`](../plan.md) 충돌 설계

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.8
- [`docs/conflict-resolution.md`](../conflict-resolution.md)
- [`docs/phase1-coordination.md`](../phase1-coordination.md)
