# 평가 항목 응답 가이드 (responses)

`평가항목.md`의 22개 항목에 대한 **상세 설명·충족 기준·모범 답변·증빙 방법**을 정리한 문서 모음입니다.

---

## 문서 구성

| 구분 | 범위 | 파일 |
|------|:----:|------|
| **필수 수행** | 1–8 | 저장소·PR·리뷰·충돌·문서 증빙 |
| **개념 설명** | 9–17 | 워크플로우·GitHub Flow 원칙 |
| **심화 시나리오** | 18–21 | 충돌·핫픽스·반복 충돌 등 |
| **보너스** | 22 | 리베이스 (선택 수행) |

---

## 파일 목록

### 1. 필수 수행 (1–8)

| # | 제목 | 파일 |
|:-:|------|------|
| 1 | 팀 저장소 및 협업 권한 | [response_1.md](./response_1.md) |
| 2 | Branch Protection 및 PR 전용 병합 | [response_2.md](./response_2.md) |
| 3 | 이슈–PR 연동 및 추적성 | [response_3.md](./response_3.md) |
| 4 | 팀원별 PR 병합 기여 | [response_4.md](./response_4.md) |
| 5 | 코드 리뷰 참여 및 반영 | [response_5.md](./response_5.md) |
| 6 | 충돌 해결 기록 (비자명 포함) | [response_6.md](./response_6.md) |
| 7 | Git 트러블슈팅 4종 실습 | [response_7.md](./response_7.md) |
| 8 | 협업 문서 3종 구조 | [response_8.md](./response_8.md) |

### 2. 개념 설명 (9–17)

| # | 제목 | 파일 |
|:-:|------|------|
| 9 | 브랜치 전략과 작업 단위 분할 | [response_9.md](./response_9.md) |
| 10 | PR 본문 What / Why / How 규칙 | [response_10.md](./response_10.md) |
| 11 | 코드 리뷰 최소 품질 기준 | [response_11.md](./response_11.md) |
| 12 | 충돌 대응 흐름 (공유 → 해결 → 기록) | [response_12.md](./response_12.md) |
| 13 | 트러블슈팅 로그 재현 가능성 | [response_13.md](./response_13.md) |
| 14 | main을 항상 배포 가능 상태로 유지 | [response_14.md](./response_14.md) |
| 15 | PR + 승인 병합의 이유 | [response_15.md](./response_15.md) |
| 16 | 이슈–PR 연동의 이유 | [response_16.md](./response_16.md) |
| 17 | reset 대신 revert를 쓰는 이유 | [response_17.md](./response_17.md) |

### 3. 심화 시나리오 (18–21)

| # | 제목 | 파일 |
|:-:|------|------|
| 18 | 충돌 마커와 비자명 충돌 의사결정 | [response_18.md](./response_18.md) |
| 19 | 긴급 핫픽스 처리 순서 | [response_19.md](./response_19.md) |
| 20 | 의미 없는 커밋 메시지 개선 | [response_20.md](./response_20.md) |
| 21 | 반복 충돌 원인 분석과 예방 | [response_21.md](./response_21.md) |

### 4. 보너스 (22)

| # | 제목 | 파일 |
|:-:|------|------|
| 22 | 리베이스의 장점과 협업 위험 | [response_22.md](./response_22.md) |

---

## 각 response 파일 공통 구조

```text
# 평가 항목 N — 제목
  → 구분 · 평가 기준 표

## 이 항목이 확인하는 것
## 상세 설명
## 충족 기준 (체크리스트)     ← 필수 수행 항목
## 모범 답변 예시             ← 개념·심화 항목
## 평가 포인트                 ← 개념·심화 항목
## 증빙 방법 / 증빙·교차 확인
## 흔한 실수
## 관련 문서
```

---

## 참고

- 평가 기준 원문: [`../평가항목.md`](../평가항목.md)
- 과제 명세: [`../subject_korean.md`](../subject_korean.md)
- 제출 인덱스: [`../../SUBMISSION.md`](../../SUBMISSION.md)
