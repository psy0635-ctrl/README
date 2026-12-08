# REFRESH 본선 제출 판단표 · 초안

도형준 · ADE-158 · 12월 10일 현장 사용 · 한국시간

## 사전 준비 상태 · 12월 7일 최신화

- [ADE-158](https://linear.app/ade0033/issue/ADE-158)에 판단표와 PR 양식, 공식판 DOCX 재현 ZIP이 있습니다. 팀 교차 실행과 대체 담당 확정이 남았습니다.
- [세은 PDF·Excel 초안](https://linear.app/ade0033/issue/ADE-161#comment-f99a75b9-3aa7-43f2-b3cb-fa8332eeb378)은 제출됐습니다. 67개 manifest·전체 경로·검색 원시값을 연결합니다. 석현·수용의 마지막 태스크는 이 시점에 새 결과물이 아직 등록되지 않았습니다.
- 대회 전에는 공식판 실행·정답 판정·원시 로그 확인·DOCX 반례 인계를 리허설합니다. 개선판의 Windows A/B와 제출 코드는 12월 10일 현장 산출물입니다.

## 13:20 · 기준판 고정

- 당일 AutoRAG `main` SHA `________` · Dupey 버전/바이너리 `________` · MinSync 버전 `________` · Windows 측정 PC `________`.
- 공식 `main`에 같은 변경이 들어갔는지 확인하고 기준판에서 세 파일 검색과 DOCX 대표 선택 반례를 실행합니다. 12월 7일 확인점은 `9bc11ce7`이며 스캔 실패 경고 PR #2206이 이미 포함돼 있습니다. [확인한 공식 커밋](https://github.com/Marker-Inc-Korea/AutoRAG/commit/9bc11ce7bbd3e2614d021572bb779e5b79239ca6) · [PR #2206](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2206)

**연결할 위치**　`refresh` → `syncParsedMirrors` → `exactDuplicateExclusions` → 폴더별 `scanWithDupey` → `selectExactDuplicateExclusions` → 파싱·MinSync 색인. 정확 모드는 폴더별 Dupey 호출에 연결합니다. 공식 Dupey 0.3.3처럼 옵션이 없는 경우의 일반 스캔 경로를 확인합니다. 옵션 미지원, 도움말 조회 실패, 실제 스캔 실패는 서로 다른 상태로 기록합니다. [REFRESH 시작점](https://github.com/Marker-Inc-Korea/AutoRAG/blob/9bc11ce7bbd3e2614d021572bb779e5b79239ca6/src/agent/agent.ts#L4346) · [Dupey 호출](https://github.com/Marker-Inc-Korea/AutoRAG/blob/9bc11ce7bbd3e2614d021572bb779e5b79239ca6/src/agent/agent.ts#L5076) · [대표 선택](https://github.com/Marker-Inc-Korea/AutoRAG/blob/9bc11ce7bbd3e2614d021572bb779e5b79239ca6/src/dupey/filter.ts#L16)

**사전 확인 · 단독 후보**　공식 AutoRAG `9bc11ce7`과 Dupey 0.3.3의 Linux REFRESH에서 DOCX 두 개만 있으면 `internal-new.docx`가 검색됐고, 유사 Markdown을 추가하면 `fs-new.docx`와 유사 Markdown이 검색됐습니다. 두 시험에서 Dupey의 DOCX 상대 순서는 같았습니다. 행사 당일 고정한 SHA에서 다시 확인합니다. 입력·명령·원시 결과는 `autorag-refresh-docx-stock-repro-2026-12-07.zip`에 있습니다.

## 15:30 · 제출 범위 결정

| 확인할 것 | 통과 증거 | 담당 |
| --- | --- | --- |
| 실제 실행 모드 | 바이너리 경로·SHA-256·버전, 실제 인수의 `--text-exact-only`, 정상 JSON·자식 프로세스 종료 상태, 경고 원시 로그 | [석현 · ADE-159](https://linear.app/ade0033/issue/ADE-159) |
| 검색 정확성 | 기대 대표·제외 상대경로와 실제 검색이 일치. 공식판의 기존 실패를 표시하고 새 검색 누락이 없는지 확인 | [세은 · ADE-161](https://linear.app/ade0033/issue/ADE-161) |
| 측정 준비 | 같은 Windows PC·입력·색인 시작 상태에서 무변경과 4개 수정 A/B를 끝낼 수 있음. 회차 ID마다 실제 모드·정답·두 시간의 원시 로그를 연결 | [수용 · ADE-160](https://linear.app/ade0033/issue/ADE-160) |

- **연동 계속**　실제 정확 모드와 검색 정확성이 이미 확인됐고, 남은 시간에 Windows A/B를 끝낼 수 있으면 연동을 계속합니다.
- **AutoRAG 단독으로 전환**　위 조건을 못 맞추면, 당일 공식 `main`과 공식 Dupey에서 동일 DOCX 두 사본에 유사 Markdown을 추가했을 때 대표가 바뀌는 반례를 재현한 경우에 한해 그 문제 한 건을 선택합니다. 수정 후에는 기대 대표의 전체 상대경로와 실제 검색 결과로 통과를 판정합니다.
- **단독 후보도 재현 안 됨**　재현 결과를 남기고 현재 공식판에서 확인되는 변경만 검토합니다. 재현이나 검증 없이 해결을 주장하지 않습니다.

## 17:30 · PR과 데모 확인 → 18:00 제출

- **성능 문구**　실행 모드와 검색 정답이 확인된 A/B 쌍으로 당일 Windows의 **전체 REFRESH** 시간이 줄어든 조건만 전체 개선으로 씁니다. 같은 빌드의 모드 비교와 공식판 대비 PR 전후 비교를 구분하고, Dupey 단계 시간·중앙값·유효 쌍 수와 느려진 조건도 남깁니다. 전체 이득이 입증되지 않으면 확인한 단계와 조건만 적습니다.
- **제출 확인**　AutoRAG PR 한 건에 문제 · 변경 · 재현 명령 · 전후 결과 · 제한을 담습니다. 사전 연구 수치와 당일 결과를 구분합니다. 제출 코드는 당일 작성하며 Dupey PR·로컬 빌드 검증은 참고로 첨부할 수 있습니다. [운영팀 답변](https://linear.app/ade0033/issue/ADE-154/refresh-1차-autorag-호출-경로와-단독-pr-범위-정리#comment-cbcd6e7d-27d2-468f-8b0b-ce329b6725f7)
- **현장 기록 칸**　15:30 결정 `________` · 근거/회차 ID `________` · PR 제출 형준 / 대체 `________` · 영상 확인 `________` · 제출 링크 `________`.
