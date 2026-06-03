# 제출 인덱스 (SUBMISSION.md)

팀원별 PR·문서·증거 링크를 한곳에 모읍니다. Phase 5에서 최종 완성합니다.

## 저장소

| 항목 | 링크 |
| ---- | ---- |
| Organization 레포 URL | https://github.com/CodysseyBMB/02.02-Git_Collaboration |

## 협업 문서

| 문서 | 링크 |
| ---- | ---- |
| `docs/CONTRIBUTING.md` | https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/CONTRIBUTING.md |
| `docs/conflict-resolution.md` | https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/conflict-resolution.md |
| `docs/troubleshooting-log.md` | https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/troubleshooting-log.md |

## Git 히스토리 증빙

```text
$ git log --oneline --graph --all
*   db06d67 (HEAD -> docs/20-final-submission, origin/main, origin/HEAD, main) Merge pull request #18 from CodysseyBMB/docs/troubleshooting-log
|\
| * 884027c docs: unify troubleshooting-log author format per review
| * 4775e5f docs: add git troubleshooting log (4 scenarios)
* |   b9535d4 Merge pull request #16 from CodysseyBMB/feature/docs-conflict-resolution
|\ \
| |/
|/|
| * 8ebcf93 docs: add PR body template for conflict-resolution
| * 749abc1 docs: record conflict A and B resolution
|/
| * ef6603e (origin/docs/record-conflict-resolution) docs: record conflict resolution process
|/
*   fe04162 Merge pull request #14 from CodysseyBMB/feature/6-text-improve
|\
| * a41d7a2 feat: add word_count to text utils
|/
*   23928ad Merge pull request #10 from CodysseyBMB/feature/5-rename-text
|\
| * a0e64d7 refactor: rename text_utils module to string_utils
* |   84863f4 Merge pull request #12 from CodysseyBMB/feature/4-collection-utils
|\ \
| |/
|/|
| * 6d45048 feat: add collection_utils (chunk, unique)
|/
*   022bf18 Merge pull request #5 from CodysseyBMB/feature/3-number-utils
|\
| *   4f64cd9 Merge branch 'main' into feature/3-number-utils
| |\
| |/
|/|
* |   c6eecf2 Merge pull request #8 from CodysseyBMB/feature/2-date-utils
|\ \
| * \   946bbb0 Merge branch 'main' into feature/2-date-utils
| |\ \
| |/ /
|/| |
* | |   eace03d Merge pull request #6 from CodysseyBMB/feature/1-text-utils
|\ \ \
| * | | 93d9831 feat: add text_utils utility functions
|/ / /
| * / e0437fb feat: add date utility functions
|/ /
| * d17015f feat: add number_utils format_currency and clamp
|/
*   f3f5827 Merge pull request #2 from CodysseyBMB/feature/0-scaffold
|\
| * 9211e15 chore: scaffold repo structure and collaboration docs
|/
* dbfc364 docs: add subject and plan documents
```

## 멤버별 기여

| 항목 | 팀원1 | 팀원2 | 팀원3 |
| ---- | ----- | ----- | ----- |
| GitHub 프로필 | [@mulloc1](https://github.com/mulloc1) | [@Wattamelon](https://github.com/Wattamelon) | [@yejibaek12](https://github.com/yejibaek12) |
| 머지된 PR (2+) | [PR #6 text-utils](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/6), [PR #14 text-improve](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) | [PR #8 date-utils](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/8), [PR #12 collection-utils](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/12) | [PR #5 number-utils](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/5), [PR #10 rename-text](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10) |
| 작성한 리뷰 (2+, 본인 PR 제외) | [PR #5](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/5), [PR #12](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/12) | [PR #10](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10), [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) | [PR #8](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/8), [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) |
| 본인 PR 리뷰 반영 (1+) | [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) — `word_count` spacing/style review 반영 | [PR #12](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/12) — `collection_utils` 리뷰 반영 | [PR #10](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10) — 리네임 경로·README 리뷰 반영 |
| 충돌 해결 기여 | [PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) — 충돌 B 해결, [PR #16](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/16) — 문서 작성 | [PR #16](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/16) 리뷰, `conflict-resolution.md` 검토 | [PR #5](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/5) — 충돌 A 해결, [PR #10](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10) — 리네임 충돌 전제 |
| 트러블슈팅 작성 | [amend, stash](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/troubleshooting-log.md) | [reset --soft](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/troubleshooting-log.md) | [revert](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/troubleshooting-log.md) |

### Phase 0 — 스캐폴딩

| 항목 | 링크 |
| ---- | ---- |
| 초기 스캐폴딩 | [PR #2](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/2)에서 처리 |
| PR #0 (`feature/0-scaffold`) | [PR #2](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/2) |

### Phase 1–2 — 유틸 PR

| PR | 담당 | 링크 |
| -- | ---- | ---- |
| PR#1 text-utils | 팀원1 | [GitHub PR #6](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/6) |
| PR#2 date-utils | 팀원2 | [GitHub PR #8](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/8) |
| PR#3 number-utils | 팀원3 | [GitHub PR #5](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/5) |
| PR#4 collection-utils | 팀원2 | [GitHub PR #12](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/12) |
| PR#5 rename-text | 팀원3 | [GitHub PR #10](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/10) |
| PR#6 text-improve | 팀원1 | [GitHub PR #14](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/14) |

### Phase 3 — 충돌 해결

| 항목 | 링크 |
| ---- | ---- |
| 충돌 해결 기록 PR | [GitHub PR #16](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/16) |
| 충돌 A 해결 커밋 | [`4f64cd9`](https://github.com/CodysseyBMB/02.02-Git_Collaboration/commit/4f64cd9) |
| 충돌 B 해결 커밋 | [`a41d7a2`](https://github.com/CodysseyBMB/02.02-Git_Collaboration/commit/a41d7a2) |
| 충돌 B main 머지 | [`fe04162`](https://github.com/CodysseyBMB/02.02-Git_Collaboration/commit/fe04162) |

### Phase 4 — Git 트러블슈팅

| 항목 | 링크 |
| ---- | ---- |
| 이슈 #17 | [GitHub Issue #17](https://github.com/CodysseyBMB/02.02-Git_Collaboration/issues/17) |
| 트러블슈팅 기록 PR | [GitHub PR #18](https://github.com/CodysseyBMB/02.02-Git_Collaboration/pull/18) |
| 기록 문서 | [`docs/troubleshooting-log.md`](https://github.com/CodysseyBMB/02.02-Git_Collaboration/blob/main/docs/troubleshooting-log.md) |

### Phase 5 — 최종 제출 정리

| 항목 | 링크 |
| ---- | ---- |
| 이슈 #20 | [GitHub Issue #20](https://github.com/CodysseyBMB/02.02-Git_Collaboration/issues/20) |
| 최종 제출 PR | 작성 예정 |
