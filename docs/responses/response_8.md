# 평가 항목 8 — 협업 문서 3종 구조

| 구분 | 필수 수행 · 문서 |
|------|------------------|
| **평가 기준** | `docs/CONTRIBUTING.md`, `docs/conflict-resolution.md`, `docs/troubleshooting-log.md`가 존재하고 템플릿 수준의 구조를 갖추었는가? |

---

## 이 항목이 확인하는 것

팀이 협업 규칙·충돌·트러블슈팅을 **문서화**했는지, 각 문서가 과제가 요구한 **최소 섹션 구조**를 갖추었는지 검증합니다.

---

## 상세 설명

### 필수 문서 3종

| 문서 | 역할 | 최소 포함 내용 |
|------|------|----------------|
| `CONTRIBUTING.md` | 협업 규칙 | 브랜치 네이밍, 커밋 컨벤션, PR 규칙, 리뷰 규칙, 충돌 대응 흐름 |
| `conflict-resolution.md` | 충돌 기록 | 발생 상황, 마커, 의미, 해결 근거, 결과 링크 (2건+) |
| `troubleshooting-log.md` | 트러블슈팅 | 4종 시나리오별 상황·명령·Before/After·작성자 |

### "템플릿 수준의 구조"란?

- 빈 파일이나 한 줄 요약만 있는 것은 **미충족**
- 섹션 제목·표·코드 블록 등으로 **다른 팀원이 같은 형식으로 추가**할 수 있는 뼈대가 있어야 함
- Phase별로 점진 보강해도 되지만, 최종 제출 시 위 최소 내용이 채워져 있어야 함

---

## 충족 기준 (체크리스트)

### CONTRIBUTING.md

- [ ] 브랜치 네이밍 규칙
- [ ] 커밋 메시지 컨벤션
- [ ] PR 본문 규칙 (What/Why/How, Closes #N)
- [ ] 코드 리뷰 최소 품질 기준
- [ ] 충돌 발생 시 기본 흐름

### conflict-resolution.md

- [ ] 충돌 2건 이상 기록
- [ ] 마커·해결 근거·PR/커밋 링크

### troubleshooting-log.md

- [ ] 4종 시나리오 섹션
- [ ] 작성자·Before/After 로그

---

## 증빙 방법

| 확인 위치 | 확인 내용 |
|-----------|-----------|
| `docs/` 디렉터리 | 3개 파일 존재 |
| `SUBMISSION.md` | 문서 링크 |
| GitHub blob 링크 | main 브랜치에 반영 |

### 본 프로젝트 예시

- [CONTRIBUTING.md](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/CONTRIBUTING.md) — 5개 대섹션 완비
- [conflict-resolution.md](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/conflict-resolution.md) — 충돌 A·B
- [troubleshooting-log.md](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/troubleshooting-log.md) — 4시나리오 + 비교 표

---

## 흔한 실수

- `README.md`에만 규칙을 쓰고 `CONTRIBUTING.md` 누락
- 충돌·트러블슈팅 문서가 템플릿 제목만 있고 본문 비어 있음
- 문서가 PR에만 있고 `main`에 merge되지 않음

---

## 관련 문서

- [`docs/subject_korean.md`](../subject_korean.md) §2.2, §4.10
- [`docs/CONTRIBUTING.md`](../CONTRIBUTING.md)
- [`docs/conflict-resolution.md`](../conflict-resolution.md)
- [`docs/troubleshooting-log.md`](../troubleshooting-log.md)
