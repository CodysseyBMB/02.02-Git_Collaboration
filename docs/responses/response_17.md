# 평가 항목 17 — reset 대신 revert를 쓰는 이유


| 구분        | 개념 설명 · GitHub Flow 핵심 원칙                                       |
| --------- | --------------------------------------------------------------- |
| **평가 기준** | 원격에 push된 커밋을 되돌릴 때 `reset` 대신 `revert`를 선택해야 하는 이유를 설명할 수 있는가? |


---

## 이 항목이 확인하는 것

`reset`과 `revert`의 **기술적 차이**를 넘어, **공유된 원격 히스토리**를 다룰 때 왜 `revert`가 협업에 안전한지 설명할 수 있는지 평가합니다.

---

## 상세 설명

### reset vs revert 핵심 차이


| 명령           | 히스토리                                 | 원격 push 후                       |
| ------------ | ------------------------------------ | ------------------------------- |
| `git reset`  | 커밋 포인터를 **되돌려** 이후 커밋이 사라진 것처럼 보임    | **force push** 필요 → 타인 브랜치와 충돌  |
| `git revert` | 문제 커밋을 **그대로 두고** 반대 변경의 **새 커밋** 추가 | **일반 push** 가능, 히스토리 rewrite 없음 |


### 협업에서 reset이 위험한 이유

1. 이미 pull한 팀원의 로컬 히스토리와 **불일치**
2. force push로 **남의 커밋 참조가 깨짐**
3. PR·Issue·CI가 가리키던 커밋 해시가 **무효화**
4. "누가 언제 무엇을 되돌렸는지" 추적이 어려워짐

### revert가 협업에 맞는 이유

1. 히스토리가 **추가만** 되므로 pull/rebase가 안전
2. Revert 커밋 메시지에 **무엇을 되돌렸는지** 명시
3. 필요 시 **revert of revert**로 복구 가능
4. `main` Branch Protection과 **force push 없이** 호환

### 언제 reset을 써도 되는가

- **아직 push하지 않은** 로컬 커밋 정리
- `sandbox/`* 실습 브랜치 (본 프로젝트 Phase 4 reset 실습)
- 팀 전체가 합의한 **비공개** 브랜치

---

## 모범 답변 예시

> `reset`은 브랜치 포인터를 옮겨 커밋을 히스토리에서 제거하는데, 이미 `origin/main`에 push된 커밋에 쓰려면 **force push**가 필요합니다. 다른 팀원은 이미 그 커밋을 base로 브랜치를 만들었을 수 있어 히스토리가 갈라지고 충돌이 납니다.
>
> `revert`는 문제 커밋을 삭제하지 않고 **되돌리는 새 커밋**을 추가합니다. 우리 실습에서 `785e5fe Revert "fix: accidental demo file"`처럼 원본 `394cb39`는 남고 그 위에 Revert만 쌓입니다. 그래서 `main`에서 협업을 깨지 않고 실수를 수정할 수 있습니다. 로컬·push 전 정리는 `reset --soft`, 공유된 `main`은 `revert`로 구분합니다.

---

## 평가 포인트


| 수준      | 기준                                               |
| ------- | ------------------------------------------------ |
| **충족**  | 히스토리 rewrite·force push·팀 영향 + revert 장점 + 사용 구분 |
| **부분**  | "revert가 안전하다"만 말하고 이유 부족                        |
| **미충족** | 두 명령 차이 설명 불가                                    |


---

## 증빙·교차 확인

- `[docs/troubleshooting-log.md](../troubleshooting-log.md)` 시나리오 2·3
- 명령 비교 요약 표
- Before/After 로그 (`394cb39` + `785e5fe`)

---

## 관련 문서

- `[docs/subject_korean.md](../subject_korean.md)` §3 목표 5
- `[docs/troubleshooting-log.md](../troubleshooting-log.md)`

