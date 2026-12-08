# AutoRAG REFRESH 현재 검증보고서 · 2026년 12월 7일

## 팀 상태와 근거

| 담당 | 확인한 결과 | 다음 증거 |
| --- | --- | --- |
| 도형준 | ADE-158 판단표·PR 양식·DOCX 공식판 재현 ZIP | 다른 팀원 실행과 근거 링크, 제출 대체 담당 |
| 강석현 | ADE-155 1차 Dupey 출력표. ADE-159 마지막 결과는 등록 확인 전 | 공식 Dupey 재현 인계, 실제 실행 모드와 종료 근거 |
| 박수용 | ADE-156 Windows 공식판 초기·삭제 후·검색 성공, 종료 0 | ADE-160 67개 무변경/4개 수정 공식판 리허설, 동일 조건 복원·원시 기록 |
| 장세은 | ADE-161 경로 정답표·조건 분석 PDF/Excel 초안 제출 | 동명 파일·67개 manifest·반례 원시 경로와 검색 연결 |

마지막 태스크 네 건의 표시 상태는 Todo다. 완료한 산출물과 리허설 대기 상태를 구분한다. [형준](https://linear.app/ade0033/issue/ADE-158) · [석현](https://linear.app/ade0033/issue/ADE-159) · [수용](https://linear.app/ade0033/issue/ADE-160) · [세은 자료](https://linear.app/ade0033/issue/ADE-161#comment-f99a75b9-3aa7-43f2-b3cb-fa8332eeb378)

## 구현 범위와 기준판

REFRESH의 정확 중복 검사에서 파일 읽기와 정확 해시는 유지하고, 텍스트 유사도 연산을 줄이는 설계다. 증분 검사 #2100은 열린 별도 과제다. 12월 7일 확인한 main은 `9bc11ce7`이며 #2206의 스캔 실패 진단이 이미 들어 있다. 공식 Dupey 최신 공개 버전은 0.3.3이다. 당일 SHA와 릴리스 상태를 재확인한다. [호출 경로](https://github.com/Marker-Inc-Korea/AutoRAG/blob/9bc11ce7bbd3e2614d021572bb779e5b79239ca6/src/agent/agent.ts#L5076) · [#2206](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2206) · [#2100](https://github.com/Marker-Inc-Korea/AutoRAG/issues/2100) · [Dupey](https://github.com/NomaDamas/dupey/releases/tag/v0.3.3)

## 실제 검증 결과

- **Windows 공식판** — AutoRAG `d477f4dc`, Dupey 0.3.3, MinSync 0.7.9와 Node 24.16.0. 세 파일의 초기 대표 선택과 대표 삭제 뒤 남은 사본 검색이 통과했다. Bun 초기 설치 실패 및 복구가 팀 기록에 있다. 성공 로그는 기본 동작과 종료 코드의 근거다. 네이티브 Windows의 개선판 속도 A/B는 미측정이다. [Windows 원시 로그](https://linear.app/ade0033/issue/ADE-156#comment-288130fd-97bc-4cf4-bfe6-93335d2a5ae8)
- **DOCX 대표 반례** — Linux에서 공식 `9bc11ce7`/Dupey 0.3.3/MinSync 0.7.9를 실행했다. 동일 DOCX 두 개에서는 `internal-new.docx`가 검색됐다. 유사 Markdown을 더하자 `fs-new.docx`와 Markdown이 검색됐다. Dupey의 두 DOCX 상대 순서는 같았다. 포맷·입력·명령과 원시 JSONL은 ADE-158에 첨부했다. 행사 당일 최신 공식 SHA에서 재현 후 후보 범위를 확정한다. [재현 묶음](https://linear.app/ade0033/issue/ADE-158)
- **오래된 지문** — 동일 공식 main에서 합성 지문을 주입했다. 지문 없이 두 폴더를 검색하면 기대 문서가 나왔고, 이전 지문이 남은 두 폴더 조건에서는 원본이 디스크에 있어도 미러·검색에서 빠졌다. 실제 OneDrive·SMB 발생 경로와 빈도는 미확인이다. [정답표와 추가 조건](https://linear.app/ade0033/issue/ADE-161)
- **스캔 실패 진단** — #2206 관련 공식 테스트 3개 파일·32개 테스트를 실행해 통과했다. 새 경고는 실패가 드러나게 한다. 정확 옵션 미지원, 도움말 실패, 실제 스캔 실패는 서로 구별해 기록한다. [공식 변경](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2206)

## 기존 성능 회차

| 회차 | 환경·입력 | 무변경 | 4개 수정 |
| --- | --- | --- | --- |
| 12/4 | Linux 혼합 373개 | 76.18% 단축 | 45.13% 단축 |
| 12/5 | Linux 혼합 373개 재검증 | 74.41% 단축 | 38.33% 단축 |
| 12/5 | Wine 공개 67개 | 17.85% 단축 | 1.18% 증가 |

두 Linux 수치는 다른 회차다. 같은 빌드의 일반/정확 모드 차이와 공식판 대비 PR 전후도 따로 기록한다. 20개 실험은 이전 패치와 다른 문서 구성을 써, 문서 수 임계값의 근거로 쓰기 어렵다. 상세 사전 원시 CSV와 최신 사례는 프로젝트 최신 실행계획서 PDF의 첨부에서 확인할 수 있다. [프로젝트 리소스](https://linear.app/ade0033/project/autorag-해커톤-성능-개선-315a2485f056)

## 다음 완료 조건

대회 전에는 다른 팀원 한 명이 공식판 실행 → 전체 경로·검색 정답 확인 → 원시 로그 확인 → DOCX 후보 재현을 이어서 한다. 당일에는 같은 회차 ID에 실제 모드·경로·검색·Dupey/전체 시간을 연결한다. 15:30까지 정확 모드와 정답을 확인해 연동 범위를 판정하고, 실패하면 당일 공식판에서 재현된 대표 선택 한 건으로 좁힌다. 17:30에 PR·영상 확인, 18:00에 제출한다. [제출 판단표](https://linear.app/ade0033/issue/ADE-158) · [운영팀 답변](https://linear.app/ade0033/issue/ADE-154/refresh-1차-autorag-호출-경로와-단독-pr-범위-정리#comment-cbcd6e7d-27d2-468f-8b0b-ce329b6725f7)
