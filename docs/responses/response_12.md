# 평가 항목 12 — 충돌 대응 흐름 (공유 → 해결 → 기록)

| 구분 | 개념 설명 · 워크플로우 · 운영 규칙 |
|------|-----------------------------------|
| **평가 기준** | 충돌 발생 시, 팀이 어떤 흐름(공유 → 해결 → 기록)으로 대응했는지 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

충돌을 **개인이 조용히 해결**한 것이 아니라, 팀 프로세스에 따라 **공유·합의·문서화**까지 이어지는지 설명할 수 있는지 평가합니다.

---

## 상세 설명

### 권장 3단계 흐름

```text
공유 → 해결 → 기록
```

| 단계 | 내용 | 도구·산출물 |
|------|------|-------------|
| **공유** | 어떤 브랜치·PR·파일에서 충돌 났는지 팀에 알림 | 채널 메시지, Issue 코멘트, PR 코멘트 |
| **해결** | 마커 해석, 양쪽 변경 의미 파악, **합의** 후 편집 | `git status`, 로컬 merge/rebase, smoke test |
| **기록** | 상황·마커·근거·결과를 문서·PR에 남김 | `conflict-resolution.md`, 해결 커밋·PR 링크 |

### CONTRIBUTING.md에 정의된 절차 (요약)

1. `git status`로 충돌 파일 확인
2. 충돌 마커(`<<<<<<<`, `=======`, `>>>>>>>`) 읽기
3. 한쪽을 무조건 버리지 않고 **최종 결과 합의**
4. 마커 제거·staging·`rebase --continue` 또는 merge 완료
5. smoke test 실행
6. `docs/conflict-resolution.md`에 기록

---

## 모범 답변 예시

> 충돌이 나면 먼저 **어떤 PR과 브랜치가 겹쳤는지** 팀 채널에 공유합니다. 예를 들어 충돌 B는 PR #5(리네임)와 PR #6(`word_count` 추가)가 겹친 상황이었고, GitHub 웹에서 "too complex"가 떠서 로컬 rebase로 해결한다고 공유했습니다.
>
> 해결 단계에서는 마커를 읽고 **최종 모듈명은 `string_utils`로 유지**하되 `word_count`는 통합한다는 합의를 했습니다. 해결 후 `python3 -c "from src.utils import ..."` smoke test로 검증했습니다.
>
> 마지막으로 `conflict-resolution.md`에 발생 상황, 마커 캡처, 해결 근거, 커밋 `a41d7a2`·PR #14 링크를 기록해 이후 팀원이 재현할 수 있게 했습니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 3단계 각각의 행동·도구·산출물을 구체 사례와 연결 |
| **부분** | "충돌 나면 고친다" 수준, 기록·공유 누락 |
| **미충족** | 팀 흐름을 설명하지 못함 |

---

## 증빙·교차 확인

- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §5
- [`docs/conflict-resolution.md`](../conflict-resolution.md) 충돌 A·B
- 관련 PR (#5, #14, #16)

---

## 흔한 실수

- 충돌 해결은 했지만 문서·PR에 기록 없음
- 한쪽 변경을 임의로 버리고 팀 합의 없음
- GitHub 웹만으로 해결 시도하다 실패 기록 없음

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.8
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §5
- [`docs/conflict-resolution.md`](../conflict-resolution.md)
