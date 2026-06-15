# 평가 항목 19 — 긴급 핫픽스 처리 순서

| 구분 | 심화 시나리오 |
|------|---------------|
| **평가 기준** | `main`에 긴급 핫픽스가 필요하다면, GitHub Flow에서 어떤 순서로 처리할지 설명할 수 있는가? |

---

## 이 항목이 확인하는 것

긴급 상황에서도 **main 보호·PR·리뷰 원칙을 어떻게 적용**할지, 실무적인 처리 순서를 설명할 수 있는지 평가합니다.

---

## 상세 설명

### GitHub Flow에서 핫픽스 기본 원칙

- `main`에 **직접 push하지 않는다** (Branch Protection 유지)
- 다만 **PR·리뷰 절차를 최소화·가속**할 수는 있다
- 핫픽스도 결국 `main`으로 merge되어 **모든 사람이 동일한 수정**을 받아야 함

### 권장 처리 순서

```text
1. main 최신화 확인 (git fetch / pull)
2. hotfix/* 브랜치를 main에서 분기
3. 최소 변경으로 수정 + 로컬 검증
4. PR 생성 (What/Why/How, 긴급 맥락 명시)
5. 리뷰어 지정 · 빠른 리뷰 (가능하면 1명 approve)
6. CI/smoke test 통과 확인
7. main에 merge
8. 팀에 공지 · 관련 Issue/PR 링크 공유
9. (필요 시) 열린 feature 브랜치에 main 반영 (merge/rebase)
```

### 긴급 시 완화 가능한 것 vs 유지해야 할 것

| 완화 가능 | 유지 필수 |
|-----------|-----------|
| 리뷰 대기 시간 단축 | PR 경로로 merge |
| 변경 범위 최소화 | smoke test·핵심 검증 |
| 이슈를 hotfix 전에 빠르게 생성 | `main` 직접 push 금지 |
| 짝 리뷰(paired review) | 변경 기록·추적성 |

### stash와의 연결

작업 중 WIP가 있을 때 긴급 전환은 `git stash` → hotfix 브랜치 → merge 후 `stash pop` (본 프로젝트 시나리오 4).

---

## 모범 답변 예시

> 긴급 핫픽스가 필요하면 먼저 `main`에서 `hotfix/이슈번호-요약` 브랜치를 만듭니다. 수정은 **최소 diff**로 하고, 로컬에서 재현·검증한 뒤 PR을 올립니다. PR 본문 Why에 "프로덕션 장애·보안 패치" 등 긴급 사유를 적어 리뷰어가 범위를 좁혀 볼 수 있게 합니다.
>
> Branch Protection은 유지하되, 팀에서 합의한 리뷰어가 **빠르게 approve**하면 merge합니다. merge 후에는 팀 채널에 PR 링크를 공유하고, 진행 중이던 `feature/*` 브랜치는 `git merge main` 또는 rebase로 핫픽스를 받아 같은 버그를 다시 만들지 않습니다. WIP가 있었다면 `stash`로 잠깐 치워 두고 돌아옵니다.

---

## 평가 포인트

| 수준 | 기준 |
|------|------|
| **충족** | 분기→PR→리뷰→merge→공지→feature 동기화 순서 포함 |
| **부분** | "hotfix 브랜치 만든다"만 말하고 PR·팀 공유 누락 |
| **미충족** | main 직접 push를 핫픽스 답으로 제시 |

---

## 관련 문서

- [`docs/troubleshooting-log.md`](../troubleshooting-log.md) 시나리오 4 (stash)
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md) §3 PR 규칙
- [`docs/subject_korean.md`](../subject_korean.md) §4.3 GitHub Flow
