# ADE-167 Windows A/B 팀 후보 실측

기록 시각 **2026-12-10T14:40:37+09:00** · TETRIS 박수용 · 팀 인계 목표 15:25 KST

## 검증 대상과 시작 조건

- A `0d0bc519093297e6e5f453921f47d0a58b20dd50`, Git 트리 `d70cb79bee779217ff68122d7e60c0b89812e403`.
- 실제 B `eb55742e2c6c298181df02744e24c83094e99a62`, Git 트리 `335554476d6594c89586bd00b93d84d1abb401f1`. SHA-256 `6a905e5b5e4d97ce78bd5ed0b7e4b9d63deb4e16a0046dabd7888f8b734463ed`의 Drive ZIP 추출본을 재사용하고, 추출된 저장소 파일 1,964개의 내용과 상대경로를 다시 대조했다. 팀 PR #3 병합 커밋 `86cf30f34033a55ac942327b2ad94ea0068c5bd5`의 Git 트리도 같다. ZIP 추출본은 Git HEAD가 없는 스냅샷이다. [팀 PR #3](https://github.com/kangseok0427/tetris-autorag-refresh/pull/3) · [트리 근거](raw/zip-tree-verification.json)
- Windows 11 x64 빌드 26300.9974, 작업·임시 C: NTFS. Node 24.22.3, Bun 1.4.5, MinSync 0.7.9, Dupey 0.3.3. 실행 경로·바이너리 해시·버전, 코퍼스 67개와 manifest·수정 도구·mtime을 이전 Windows 검증과 대조했다. [환경](environment.json) · [사전 점검](raw/preflight.json) · [입력 검증](raw/input-verified.json)
- `parsed,minsync`, MinSync BM25, dense/sparse 임베딩 없음, 시각 처리 꺼짐, 기본 `single-parse`. A/B는 같은 설정으로 독립 초기 색인을 만들고 각자의 절대경로에 복원했다. 매 회차 색인 파일 해시·mtime과 코퍼스 해시·mtime을 비교했다. 초기 미러 66개와 검색 순서도 각각 일치했다. [최종 검증](raw/deliverable-verification.json) [시작 색인 대조](raw/seed-equivalence.json)
- 최초 색인, 인덱스 복원, 모듈 로딩, 검색 QA는 REFRESH 시간 밖이다. Node 단조 시계로 `AutoRAGAgent.refresh(false, options)`를 같은 경계에서 측정했다. 프로세스 계측은 별도 REFRESH이며 시간 행에는 계측 회차 ID를 넣었다. 계측하지 않은 시간 행의 개수는 공란이다.
- 선행 Windows 정상·취소·종료 코드 검증 13회와 A/A 5쌍을 재사용했다. 기존 23회와 13회 원본은 별도 보존했다. [ADE-163 14:19 병렬 실행 지시](https://linear.app/ade0033/issue/ADE-163)

## REFRESH 시간과 검색 판정

| 조건 | 유효 쌍 | A 중앙값 ms | B 중앙값 ms | 짝별 단축률 중앙값 | B가 빠른 쌍 |
|---|---:|---:|---:|---:|---:|
| 67개 무변경 | 5 | 5406.9 | 5406.9 | -0.41% | 2/5 |
| 4개 수정 | 5 | 7571.5 | 7501.6 | -1.92% | 2/5 |

짝별 단축률은 `100 × (A−B)/A`다. 기존 A/A는 5쌍, A1/A2 중앙값 5867.2/6040.4 ms, 짝별 절대 차이의 중앙값 4.99%, 최댓값 14.01%였다. A/A 값은 이 장비에서 관측한 변동이며 통계적 유의성 판단에 사용할 단일 임계값이 아니다. [A/A 원시 집계](raw/prior-aa-summary.json) · [A/B 쌍별 집계](raw/paired-summary.json)

| 조건 | 쌍 | 순서 | A ms | B ms | 단축률 |
|---|---|---|---:|---:|---:|
| 67개 무변경 | unchanged-01 | A→B | 5406.9 | 5434.3 | -0.51% |
| 67개 무변경 | unchanged-02 | B→A | 5263.2 | 5363.9 | -1.91% |
| 67개 무변경 | unchanged-03 | A→B | 5397.3 | 5243.4 | +2.85% |
| 67개 무변경 | unchanged-04 | B→A | 5582.8 | 5406.9 | +3.15% |
| 67개 무변경 | unchanged-05 | A→B | 5526.6 | 5549.2 | -0.41% |
| 4개 수정 | four-modified-01 | A→B | 8516.6 | 8692.2 | -2.06% |
| 4개 수정 | four-modified-02 | B→A | 7604.8 | 8535.0 | -12.23% |
| 4개 수정 | four-modified-03 | A→B | 7568.8 | 7501.6 | +0.89% |
| 4개 수정 | four-modified-04 | B→A | 7571.5 | 7437.4 | +1.77% |
| 4개 수정 | four-modified-05 | A→B | 7322.0 | 7462.8 | -1.92% |

무변경의 짝별 중앙값은 −0.41%, 4개 수정은 −1.92%이고 B는 각 조건 2/5쌍에서 빨랐다. 4개 수정의 개별 중앙값만 비교하면 B가 약 70 ms 낮지만, 교대 쌍별 비교에서는 방향이 달랐다. 기존 A/A의 변동도 고려하면 이번 장비에서 REFRESH 시간 단축은 확인되지 않았다. 별도 계측의 MinSync 시작 감소는 두 조건에서 관측했다.

각 회차의 검색 상위 8개가 조건별 A 원시 기준과 같은 순서였고, `qa-base.txt` 1위, `qa-copy.txt` 제외, 미러 전체 66개를 검사했다. 4개 수정 조건은 추가 문구가 있는 지정 경로 4개를 별도 검색했다. 정상 회차는 느린 값도 포함했다.

## 별도 프로세스 계측

| 조건과 회차 | inspect | 단독 | 공유 | 전체 MinSync | check | sync | Dupey | 검색 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 초기 색인 · [initial-seed-1-a-trace](raw/initial-seed-1-a-trace/refresh-children.json) | 3 | 3 | 0 | 9 | 2 | 2 | 0 | PASS |
| 초기 색인 · [initial-seed-2-b-trace](raw/initial-seed-2-b-trace/refresh-children.json) | 3 | 0 | 1 | 7 | 2 | 2 | 0 | PASS |
| 67개 무변경 · [unchanged-trace-unchanged-1-a-trace](raw/unchanged-trace-unchanged-1-a-trace/refresh-children.json) | 3 | 3 | 0 | 6 | 1 | 1 | 0 | PASS |
| 67개 무변경 · [unchanged-trace-unchanged-2-b-trace](raw/unchanged-trace-unchanged-2-b-trace/refresh-children.json) | 3 | 0 | 1 | 4 | 1 | 1 | 0 | PASS |
| 4개 수정 · [four-modified-trace-four-modified-1-a-trace](raw/four-modified-trace-four-modified-1-a-trace/refresh-children.json) | 4 | 4 | 0 | 9 | 2 | 2 | 0 | PASS |
| 4개 수정 · [four-modified-trace-four-modified-2-b-trace](raw/four-modified-trace-four-modified-2-b-trace/refresh-children.json) | 4 | 0 | 1 | 6 | 2 | 2 | 0 | PASS |

## 실패·미측정과 공식 귀속

- 실패 회차 0개. 현재 기록에서 새 REFRESH·검색 불일치 없음.
- 공식 Draft #2380 대조 시각 2026-12-10T14:39:47.0253692+09:00. 실제 head `cda694dc131c3afbf675a355e064698675732ead`, Git 트리 `335554476d6594c89586bd00b93d84d1abb401f1`. ADE-163은 공식 반영을 확인했다. 공식 head와 측정 후보의 Git 트리가 같다. ADE-166의 동일 코드 정확성 판정과 팀 최종 지정을 확인하기 전까지 팀 후보 실측으로 인용한다. [Draft #2380](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2380) · [HEAD·트리 원시 대조](raw/official-head-tree.json) · [ADE-164](https://linear.app/ade0033/issue/ADE-164) · [ADE-166](https://linear.app/ade0033/issue/ADE-166)
- 선행 Windows 기능·종료 검증, 원본 종료 코드 2 회귀 재현과 0/1 대조는 수정 후보 인계와 해당 `raw/unchanged-smoke-injection-*`에 있다. [선행 수정 후보 인계](../ADE-167-20261210-eb55742e/handoff.ko.md)

## 재현 명령

```powershell
& 'C:\AutoRAG Hackathon\laptop-20261208-212612\bin\python\python.exe' -I 'C:\AutoRAG Hackathon\laptop-20261208-212612\finals-20261210\ADE-167-ab-20261210-142614\bench.py' --unchanged 5 --four-modified 5
```

새 결과 공간에서 실행하는 명령이다. 회차별 원시 폴더에 `refresh-command.json`, `search-command.json`, `starting-index.json`, `search-verdict.json`이 있고 수정 회차는 `change-command.json`도 있다. [results.csv](results.csv)

## ADE-167 업데이트 초안

> Windows 11 x64에서 팀 후보 `eb55742e` 트리 `33555447`를 공식 A `0d0bc519`와 대조했습니다.  
> 67개 무변경 5쌍, A/B 중앙값 5406.9/5406.9 ms, 짝별 단축률 중앙값 -0.41%, B가 빠른 쌍 2/5.  
> 4개 수정 5쌍, A/B 중앙값 7571.5/7501.6 ms, 짝별 단축률 중앙값 -1.92%, B가 빠른 쌍 2/5.  
> 세부 회차, 검색 판정, 프로세스 계측 및 공식 Draft 트리 대조는 로컬 인계에 있습니다.

