# 도형준 REFRESH 안 추가 검증

2026년 12월 5일, 한국시간

**REFRESH의 정확 중복 선별에서 문서 유사도 계산을 생략하는 안으로 해커톤에 가져갈 근거를 확보했다.** 최신 AutoRAG에서 개선이 재현됐고, 두 검사 방식이 다른 대표 문서를 남기는 반례를 실제 Dupey로 두 건 찾았다. 보정 후 두 반례와 실행 중 Dupey 교체, 회귀 테스트, 로컬 패키지 설치가 통과했다. 해커톤에서 주장할 수 있는 범위는 문서가 많은 REFRESH의 비용 감소다. 네이티브 Windows 성능과 공식 배포 일정은 확인이 남았다.

## 어떤 비용이 줄었나

AutoRAG REFRESH는 Dupey의 파일별 `content_hash`로 정확 중복 후보를 묶고 대표 한 건을 선별한다. Dupey 0.3.3의 일반 스캔에는 이 단계에서 직접 사용하지 않는 문서 MinHash, shingle, near·contains 계산이 들어간다. 시제품은 Dupey에 `--text-exact-only`를 추가했다. AutoRAG는 실제 설치된 바이너리가 이 옵션을 지원할 때 REFRESH의 정확 중복 스캔에 사용한다. 문서를 읽고 해시하는 비용과 이미지의 유사도 처리는 유지된다. 지원이 없는 Dupey에서는 일반 스캔을 사용한다. [AutoRAG 2.16.4 소스](https://github.com/Marker-Inc-Korea/AutoRAG/blob/d477f4dcbff3d9966bf7313258efb15884c23105/src/agent/agent.ts) · [Dupey 0.3.3 스캔 소스](https://github.com/NomaDamas/dupey/blob/068b5f13ec89bf33bc1c9c49643bcfdb23d75a21/crates/dupey-cli/src/main.rs)

Dupey는 한 그룹 안에서 파일 내부 수정시각을 우선하고, 값이 없으면 파일시스템 수정시각을 사용한다. 시각이 같으면 경로로 순서를 결정한다. 같은 정확 해시 그룹이 같은 순위 기준에 속하면 유사 문서가 그룹에서 빠져도 사본끼리의 순서는 유지된다. 이 논리는 해시 하나로 묶인 파일이 실제로 서로 다른 그룹에 걸치거나, 저장된 해시와 현재 해시가 한 경로에 동시에 들어오면 깨진다. 아래 재현으로 적용 조건을 확인했다. [Dupey의 순위 계산](https://github.com/NomaDamas/dupey/blob/068b5f13ec89bf33bc1c9c49643bcfdb23d75a21/crates/dupey-core/src/rank.rs) · [AutoRAG의 기존 대표 선별](https://github.com/Marker-Inc-Korea/AutoRAG/blob/d477f4dcbff3d9966bf7313258efb15884c23105/src/dupey/filter.ts)

## 반례와 재검증

| 실제로 넣은 조건 | 수정 전 관측 | 수정 후 관측 |
| --- | --- | --- |
| 이미 로컬에서 스캔된 문서의 옛 클라우드 지문이 저장소에 남아 있음 | 한 경로가 해시 두 개에 들어갔다. 전체 스캔은 대표 1개만 남겼고, 빠른 스캔은 한 경로를 대표이면서 제외 대상으로 분류했다. | 같은 경로는 현재 스캔의 해시를 사용했다. 두 방식이 서로 다른 두 내용의 대표를 모두 보존했다. 스캔에 들어오지 않은 클라우드 파일의 저장 지문은 계속 그룹에 참여했다. |
| 빈 PDF 원본 바이트와 동일한 내용을 TXT로 저장. 양쪽에 각각 사본이 있고 TXT에 유사본이 추가됨 | Dupey는 바이트 해시 그룹과 텍스트 해시 그룹을 따로 만들었다. AutoRAG가 그룹별 순번을 직접 비교해 전체 스캔은 PDF, 빠른 스캔은 TXT를 남겼다. | 같은 그룹 안에서만 Dupey 순번을 비교하고, 그룹이 다르면 기존 대체 순위인 수정시각을 사용했다. 두 방식 모두 수정시각이 최신인 TXT를 남겼다. |
| 기존 Dupey → 시제품 → 기존 Dupey를 동일 경로에 교체. 프로세스 유지 | 처음 감지한 기능 지원 여부가 남아서 시제품 설치 후에도 일반 스캔이 이어졌다. | 설치 파일의 변경을 확인하고 버전과 옵션을 다시 감지했다. 일반 → 정확 → 일반 모드가 순서대로 실행됐다. 0.3.2로 내리는 경우 기존 최소 버전 검사를 통과하지 못했고, 옵션을 지원하는 바이너리의 실제 스캔 실패는 전체 스캔으로 재시도하지 않았다. |

반례는 실제 Dupey 프로세스와 파일을 사용했다. 클라우드 사례는 지문 저장 상태를 구성해 검증했다. OneDrive·SMB의 실제 동기화 및 네이티브 placeholder 동작은 별도 확인이 필요하다. 두 소스 저장소에는 독립적으로 적용할 수 있는 패치를 만들었다. AutoRAG 대표 선별 보정은 성능 플래그와 분리했다.

## 전체 REFRESH 실측

AutoRAG 공식 2.16.4의 `d477f4dcb`, Dupey 0.3.3 기반 시제품, 공식 MinSync 0.7.9를 사용했다. 비교군과 개선군 모두에 대표 선별 보정을 적용해 Dupey 스캔 모드 효과를 분리했다. Linux는 네트워크를 끈 Debian 컨테이너에서 실행했다. 파싱 미러와 로컬 MinSync BM25를 켰고 임베딩과 시각 처리를 끈 상태다. 쌍마다 양쪽 순서를 번갈았다. 값은 각 모드 중앙값이다. [AutoRAG 2.16.4](https://github.com/Marker-Inc-Korea/AutoRAG/releases/tag/v2.16.4) · [Dupey 0.3.3](https://github.com/NomaDamas/dupey/releases/tag/v0.3.3) · [MinSync 0.7.9](https://github.com/NomaDamas/MinSync/releases/tag/v0.7.9)

| 입력 | REFRESH 상태 | 일반 스캔 | 정확 모드 | 시간 단축률 | 개선군이 빠른 쌍 |
| --- | --- | ---: | ---: | ---: | ---: |
| 혼합 373개 | 무변경 | 667.573 ms | 170.828 ms | 74.41% | 11/11 |
| 혼합 373개 | 문서 4개 수정 | 1,201.626 ms | 741.066 ms | 38.33% | 11/11 |
| 공개 문서 67개 | 무변경 | 162.519 ms | 86.987 ms | 46.48% | 11/11 |
| 공개 문서 67개 | 문서 4개 수정 | 488.075 ms | 450.221 ms | 7.76% | 7/11 |
| 소규모 20개, 이전 측정 | 무변경 | 71.070 ms | 71.803 ms | -1.03% | 8/21 |
| 소규모 20개, 이전 측정 | 문서 4개 수정 | 108.331 ms | 111.953 ms | -3.34% | 9/21 |

373개는 공개 문서로 만든 342개, 그 사본 11개, 팀 테스트 자료 18개, 대표 선별 검증용 2개다. 67개는 공식 저장소 Markdown 65개와 대표 선별 검증용 2개다. 보정 후 Linux 두 데이터셋의 50쌍에서 미러 문서 목록, 스캔·쓰기·삭제 건수, MinSync 동기화 건수와 진단 코드가 모두 일치했다. 두 데이터셋에서 대표 파일을 삭제한 뒤 남은 사본을 실제 MinSync로 검색했다. 초기·강제 갱신은 각 1쌍이라 동작만 확인했다. 20개는 이전 패치의 측정으로 소규모 반례를 보존하기 위해 포함했다. [20개 원시 실측과 이전 Windows 호환 결과](/workspace/autorag-virtual-verification-2026-12-05.md)


Linux에서 혼합 입력 371개를 Dupey 단독으로 스캔한 7쌍의 프로세스 최대 RSS 중앙값은 11.18 MiB에서 8.38 MiB로 줄었다. 이 표본에 한정된 Dupey 프로세스의 최대 상주 메모리 수치다.

### Windows용 실행 파일을 사용한 Wine 측정

Windows x64 Node, 공식 Windows MinSync 0.7.9, 교차 빌드한 Windows Dupey로 보정 후 공개 문서 67개를 다시 측정했다. 아래 두 상태와 초기 실행·대표 삭제·강제 갱신을 포함한 17쌍에서 목록과 처리 건수가 일치했다. 대표 파일 삭제 후 남은 사본 검색도 통과했다.

| REFRESH 상태 | 일반 스캔 | 정확 모드 | 시간 단축률 | 개선군이 빠른 쌍 |
| --- | ---: | ---: | ---: | ---: |
| 무변경 | 2,378.458 ms | 1,954.019 ms | 17.85% | 6/7 |
| 문서 4개 수정 | 3,758.794 ms | 3,803.195 ms | -1.18% | 1/7 |

변경분이 있는 이 코퍼스에서는 속도 개선이 관측되지 않았다. 과거 혼합 373개 Wine 시험의 단축률은 무변경 9.24%, 4개 변경 4.20%였다. 두 시험은 Windows 실행 파일의 호환성 및 조건별 성능에 대한 근거다. NTFS 위 네이티브 Windows의 수치는 아직 없다. [이전 Wine 혼합 문서 원시 근거](/workspace/autorag-virtual-verification-2026-12-05.md)

## 검증 및 배포 경계

- Dupey는 `cargo fmt --all -- --check`와 `cargo test --release --offline --locked --workspace`를 실행했다. 테스트 223개가 통과했다.
- AutoRAG의 변경 파일 4개를 Biome으로 검사했고, `tsc -p tsconfig.build.json --noEmit`이 통과했다. Dupey 연동, 파싱 미러, 클라우드 관련 Vitest 90개가 통과했다. macOS 전용 파일 소실 테스트 1개는 Linux에서 건너뛰었다. 두 저장소 패치를 원본에 적용해 시제품 소스와 대조했다.
- Windows x64 Node와 교차 빌드한 Dupey 실행 파일을 Wine 11에서 실행했다. 공백·한글 경로, 두 대표 선별 반례, 동일 경로 업그레이드·롤백이 통과했다. 가상 드라이브 공간 부족으로 바이너리 복사가 실패한 첫 시도는 별도 임시 볼륨으로 옮겨 해결했다.
- 두 `.crate`를 풀고 로컬 Dupey Core를 연결한 후 `cargo install --path . --offline --locked`로 별도 경로에 설치했다. 설치한 실행 파일로 옵션 감지, 대표 선정과 업그레이드·롤백을 재검증했다. 공식 잠금 파일의 yanked 의존성 경고 2개가 있었고 빌드가 완료됐다.
- 네이티브 Windows/NTFS 환경은 현재 Cloud에서 확보되지 않았다. Windows PC나 Windows VM의 동일 디스크에서 재현할 수 있도록 PowerShell과 테스트 실행 파일을 함께 제공한다. PowerShell 7.5.4로 스크립트 문법을 검사했다. 공식 공개는 Dupey 유지보수자의 병합과 릴리스에서 확인할 수 있다. 현재 공식 0.3.3에는 신설 옵션이 없다. [Windows CI](https://github.com/NomaDamas/dupey/blob/068b5f13ec89bf33bc1c9c49643bcfdb23d75a21/.github/workflows/ci.yml) · [조직 소유자 릴리스 단계](https://github.com/NomaDamas/dupey/blob/068b5f13ec89bf33bc1c9c49643bcfdb23d75a21/.github/workflows/prepare-release.yml) · [crates.io 공개 워크플로](https://github.com/NomaDamas/dupey/blob/068b5f13ec89bf33bc1c9c49643bcfdb23d75a21/.github/workflows/release.yml)

## 해커톤 판단

**“정확 중복만 필요한 REFRESH에서, 결과 보존을 회귀 테스트로 확인하고 불필요한 유사도 계산을 생략했다”**가 검증 범위에 맞는 주장이다. 변경 없는 큰 문서 집합에서 성능 근거가 가장 강하다. 작은 집합, 변경분 파싱이 오래 걸리는 집합, 이미지 또는 동기화 시간이 주된 환경에서는 이점이 작거나 변동이 클 수 있다.

같은 문서를 다음 REFRESH에서도 열고 해시한다. 따라서 #2100의 핵심인 변경 없는 파일의 재검사 생략과 Dupey #27의 파일별 추출 캐시는 계속 열려 있다. 소스 기여는 Dupey 옵션과 AutoRAG 연동이 나뉘므로, 해커톤 제출에는 두 패치의 검토 상태와 로컬 설치 실증 범위를 명시하는 것이 적절하다. [AutoRAG #2100](https://github.com/Marker-Inc-Korea/AutoRAG/issues/2100) · [Dupey #27](https://github.com/NomaDamas/dupey/issues/27)
