# 평가 항목 1 — 팀 저장소 및 협업 권한

| 구분 | 필수 수행 · 저장소 및 브랜치 보호 |
|------|----------------------------------|
| **평가 기준** | (옵션 A/B) 저장소가 팀 단위로 1개이며, 팀원이 협업 가능한 권한으로 참여했는가? |

---

## 이 항목이 확인하는 것

Git Workflow 미션은 **개인 실습이 아니라 팀 협업**을 전제로 합니다. 따라서 평가자는 다음을 확인합니다.

- 팀 전체가 **하나의 GitHub 저장소**를 공유하는가
- 모든 팀원(3~5인)이 **push·PR·리뷰가 가능한 권한**을 갖는가
- 저장소 생성 방식이 과제에서 허용한 **옵션 A 또는 B**에 해당하는가

---

## 상세 설명

### 옵션 A (권장) — Organization 저장소

- GitHub **Organization** 아래에 팀 저장소를 생성한다.
- 팀원을 Organization 멤버로 초대하고, 저장소에는 **Write** 이상 권한을 부여한다.
- 장점: 팀 단위 권한 관리, Branch Protection, CODEOWNERS 등 협업 기능을 일관되게 적용하기 쉽다.

### 옵션 B (대체) — Collaborator 초대

- 개인 계정 소유 저장소를 만들고, 팀원을 **Collaborator**로 초대한다.
- 각 Collaborator에게 **Write** 권한이 있어야 PR 생성·브랜치 push·리뷰가 가능하다.

### "협업 가능한 권한"이란?

| 권한 | PR 생성·push | 리뷰·approve | 평가 충족 |
|------|:------------:|:------------:|:---------:|
| Read | ✗ | 제한적 | ✗ |
| Write | ✓ | ✓ | ✓ |
| Maintain / Admin | ✓ | ✓ | ✓ |

Read-only 권한만 있으면 본인 브랜치 push나 리뷰 작성이 불가능하므로 **미충족**으로 본다.

---

## 충족 기준 (체크리스트)

- [ ] 팀원 3~5인이 **동일 저장소 URL**을 `SUBMISSION.md`에 기재했다
- [ ] 저장소가 Organization(A) 또는 Collaborator 초대(B) 방식이다
- [ ] 각 팀원의 GitHub 계정이 Contributors/Collaborators에 보인다
- [ ] 팀원별 PR·리뷰 기록이 실제로 존재한다 (권한 없으면 불가능)

---

## 증빙 방법

| 확인 위치 | 확인 내용 |
|-----------|-----------|
| `SUBMISSION.md` | 저장소 URL, 팀원 GitHub 프로필 링크 |
| GitHub 저장소 → **Insights → Contributors** | 팀원별 커밋·PR 활동 |
| GitHub 저장소 → **Settings → Collaborators** 또는 Org 멤버 목록 | 권한 부여 여부 |
| PR·Review 탭 | 팀원별 실제 기여 |

### 본 프로젝트 예시

- 저장소: [02.02-Git_Collaboration](https://github.com/CodysseyBMB/02.02-Git_Collaboration) (Organization 옵션 A)
- 팀원: [@mulloc1](https://github.com/mulloc1), [@Wattamelon](https://github.com/Wattamelon), [@yejibaek12](https://github.com/yejibaek12)

---

## 흔한 실수

- 팀원마다 **개별 fork 저장소**만 운영하고 팀 저장소에 merge하지 않음
- Organization에 팀원을 초대했지만 저장소 권한이 **Read**로만 설정됨
- 한 명의 계정으로만 PR을 올리고 나머지는 문서에 이름만 기재

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §4.1
- [`SUBMISSION.md`](../../SUBMISSION.md)
