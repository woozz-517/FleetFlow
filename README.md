<h1 align="center">📦 FleetFlow</h1>

<p align="center"><strong>로봇 4대가 입고·검수·출고를 수행하는 창고 시뮬레이터</strong></p>

<p align="center"><img alt="C++17" src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat&amp;logo=cplusplus&amp;logoColor=white"> <img alt="SFML 2.6" src="https://img.shields.io/badge/SFML%202.6-427126?style=flat&amp;logo=sfml&amp;logoColor=white"></p>

<p align="center">2026.09.14 – 09.17 · 6인 팀 · 출고 예약과 불합격품 대체 처리</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#design">설계</a> · <a href="#checks">검증</a> · <a href="#run">실행</a></p>

FleetFlow는 로봇 4대가 선반과 검수장, 출고장을 오가는 과정을 시뮬레이션합니다. **검수를 통과하고 출고를 마친 수량**을 기준으로 요청을 관리하고, 불합격한 만큼 같은 품목을 다시 확보해 검수합니다.

<a name="demo"></a>

## 🎬 시연

![로봇 네 대의 위치와 시설별 작업 대기열이 표시된 관제 화면](docs/images/operation.png)

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/route.png"><img src="docs/images/route.png" alt="로봇별 이동 경로와 시설 진입 순서" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/job-history.png"><img src="docs/images/job-history.png" alt="작업별 처리 결과와 이력" width="100%"></a></td>
</tr>
<tr><td align="center">로봇별 이동 경로와 시설 진입 순서</td><td align="center">작업별 처리 결과와 이력</td></tr>
</table>

관제 화면에서 선반과 수량을 선택해 작업을 예약합니다. 로봇은 입고장과 선반, 검수장, 출고장 사이를 이동하며 작업자는 이동 경로와 진행 상태를 확인할 수 있습니다.

<a name="role"></a>

## 👨‍💻 담당 업무

- [출고 예약](src/logistics/outbound.hpp#L6-L57)에서 이미 다른 작업이 예약한 물품을 제외하고, 요청 수량을 모두 확보한 경우에만 예약을 반영했습니다.
- [대체 출고](src/logistics/outbound.hpp#L59-L96)와 [보충 입고](src/logistics/replenishment.hpp)를 연결했습니다. 같은 품목의 대체 재고가 모자라면 보충 후 다시 검수합니다.
- [실시간 시뮬레이션](src/simulation/)의 시설별 대기열, 로봇 순환 배정, 비동기 연산 구조를 분석하고 유지보수했습니다.

<a name="design"></a>

## ⚙️ 설계와 문제 해결

### 재고가 일부만 예약되는 문제

예약 도중 실패하면 일부 물품만 출고 대기열에 남을 수 있습니다. 품목별 가용 수량을 먼저 검사한 다음 창고 복사본에 출고 요청을 적용하고, 요청 전체가 성공했을 때만 원본에 반영합니다.

### 검수에서 탈락한 수량을 다시 채우는 과정

```mermaid
flowchart LR
    A["품목·수량 예약"] --> B["로봇 픽업"]
    B --> C{"검수 통과?"}
    C -->|예| D["출고 완료 후 한 번만 집계"]
    C -->|아니요| E{"같은 품목 재고?"}
    E -->|있음| B
    E -->|부족| F["보충 입고"]
    F --> B
```

예를 들어 4개 중 3개가 정상 출고되면 남은 요청은 1개입니다. 완료 상태를 반복해서 읽어도 작업 ID를 이미 집계했다면 수량을 다시 차감하지 않습니다. 대체 물품을 예약할 때도 진행 중인 예약 수를 빼서 과다 출고를 막습니다.

**로봇 이동**은 시간 기반 A*로 같은 시점에 같은 칸을 점유하거나 두 로봇이 자리를 맞바꾸는 경로를 피합니다. 시설 입구에서는 대기열과 진입 권한으로 순서를 정합니다.

<a name="checks"></a>

## 🧪 검증과 한계

| 시험 | 확인 기준 |
| --- | --- |
| [출고 예약](src/logistics/outbound.hpp#L162-L164) | 예약된 물품이 다른 출고 요청에 다시 포함되지 않아야 함 |
| [불합격 후 대체 출고](src/tests/live_tests.hpp#L31-L64) | 초기 재고 12개에서 정상 출고 4개를 채우고 남은 재고·정상 출고·불합격 수량의 합이 12개여야 함 |
| [트럭 적재](src/tests/outbound_truck_tests.hpp) | 픽업만 마친 물품과 입고 물품을 출고 적재로 집계하지 않아야 함 |

[경로·창고 엔진](src/core/)과 [화면 렌더링](src/render/)을 분리해 자체 시험과 그래픽 실행을 지원합니다. 벤치마크가 기록하는 값은 시뮬레이션 한 단계의 계산 시간입니다. 실물 로봇의 주행 오차나 통신 지연은 포함하지 않습니다.

<a name="run"></a>

## 🚀 빌드 및 실행

1. [SFML 2.6.2](https://www.sfml-dev.org/download/sfml/2.6.2/)의 **Visual C++ 17 (2022) - 64-bit** 버전을 내려받습니다.
2. 압축을 풀어 `vendor/SFML-2.6.2` 폴더에 넣습니다. (`vendor/SFML-2.6.2/include`, `vendor/SFML-2.6.2/lib`가 있어야 합니다.)
3. Visual Studio 2022에서 `FleetFlow.sln`을 열고 **x64** 구성으로 빌드합니다. 필요한 SFML DLL은 빌드할 때 실행 파일 옆으로 복사됩니다.
4. 실행하면 관제 화면이 열립니다. 글꼴은 Windows의 맑은 고딕(`C:/Windows/Fonts/malgun.ttf`)을 사용합니다.

| 실행 인자 | 동작 |
| --- | --- |
| (없음) | 그래픽 시뮬레이터 |
| `--test` | 보관 구역·경로 탐색·자동 보충·출고·작업 이력·작업자 이동·수량 입력 자체 테스트 (결과: `test-result.txt`, 실패 시 `test-error.txt`) |
| `--benchmark [파일]` | 틱 계산 시간 측정 (기본 `benchmark.txt`) |
| `--console` | 문자 입력 모드 |

### 조작

| 입력 | 동작 |
| --- | --- |
| 선반 클릭 → 칸 선택 → 입고/출고 → 작업 실행 | 작업 예약과 실행 |
| 방향키 / WASD | 작업자 이동 |
| Space | 일시정지 / 재개 |
