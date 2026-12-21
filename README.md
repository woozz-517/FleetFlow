<h1 align="center">📦 FleetFlow</h1>

<p align="center"><strong>로봇 4대가 입고·검수·출고를 수행하는 창고 시뮬레이터</strong></p>

<p align="center"><img alt="C++17" src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat&amp;logo=cplusplus&amp;logoColor=white"> <img alt="SFML 2.6" src="https://img.shields.io/badge/SFML%202.6-427126?style=flat&amp;logo=sfml&amp;logoColor=white"></p>

<p align="center">2026.09.14 – 09.17 · 6인 팀 · 출고 예약과 불합격품 대체 처리</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#design">설계</a> · <a href="#checks">검증</a> · <a href="#run">실행</a></p>

FleetFlow는 로봇 4대가 선반과 검수장, 출고장을 오가는 과정을 시뮬레이션합니다. **검수를 통과하고 출고를 마친 수량**을 기준으로 요청을 관리하고, 불합격한 만큼 같은 품목을 다시 확보해 검수합니다.

<a name="demo"></a>

## 🎬 시연

<p align="center">
  <a href="https://www.youtube.com/watch?v=afay9RR7FGo"><strong>▶ YouTube에서 전체 시연 보기 · 01:55</strong></a>
</p>

![로봇 네 대의 위치와 시설별 작업 대기열이 표시된 관제 화면](docs/images/operation.png)

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/route.png"><img src="docs/images/route.png" alt="로봇별 이동 경로와 시설 진입 순서" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/job-history.png"><img src="docs/images/job-history.png" alt="작업별 처리 결과와 이력" width="100%"></a></td>
</tr>
<tr><td align="center">로봇별 이동 경로와 시설 진입 순서</td><td align="center">작업별 처리 결과와 이력</td></tr>
</table>

관제 화면에서 품목과 수량을 선택해 입고나 출고를 예약합니다. 입고할 때는 해당 품목의 보관 구역에서 빈 칸을 자동으로 배정합니다. 작업을 실행하면 로봇별 이동 경로와 진행 상태를 확인할 수 있습니다.

<a name="role"></a>

## 👨‍💻 담당 업무

- [출고 예약](src/logistics/outbound.hpp#L6-L57)에서 이미 다른 작업이 예약한 물품을 제외하고, 요청 수량을 모두 확보한 경우에만 예약을 반영했습니다.
- [대체 출고](src/logistics/outbound.hpp#L59-L96)와 [보충 입고](src/logistics/replenishment.hpp)를 연결했습니다. 같은 품목의 대체 재고가 모자라면 보충 후 다시 검수합니다.
- 팀 공통 코드에서는 [로봇 4대에 작업을 차례로 배정하는 로직](src/simulation/live.hpp#L580-L613)과 [검수장·출고장에 한 대씩 진입시키는 로직](src/simulation/live.hpp#L141-L150)을 분석하고 유지보수했습니다. [화면 갱신과 이동 계산을 분리한 구조](src/main.cpp#L399-L422)에서 작업자의 이동 입력은 계산이 끝난 뒤 순서대로 반영됩니다.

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

팀에서 구현한 **로봇 경로 탐색**에는 시간 기반 A*를 사용합니다. 두 로봇이 동시에 같은 칸을 차지하거나 서로 자리를 맞바꾸는 경로를 피하고, 시설 입구에서는 대기열과 진입 권한으로 순서를 정합니다.

<a name="checks"></a>

## 🧪 검증

### 대체 출고 후 재고 확인

[대체 출고 시험](src/tests/live_tests.hpp#L66-L96)에서는 같은 품목 12개를 보관해 두고 4개를 요청했습니다. 검수에서 탈락한 물품을 다른 재고로 대체한 뒤, **요청한 4개가 출고됐는지** 확인했습니다. 남은 재고에 정상 출고와 검수 탈락 수량을 더한 값도 처음과 같은 12개였습니다.

[중복 예약 방지](src/logistics/outbound.hpp#L162-L166), [트럭 적재 집계](src/tests/outbound_truck_tests.hpp), [이동 중 충돌 방지](src/tests/live_tests.hpp#L197-L323) 시험도 통과했습니다.

### 벤치마크가 출고 단계에서 멈춘 이유

[벤치마크](src/tests/live_tests.hpp#L7-L51)는 입고를 요청한 물품 12개를 그대로 출고하려다 멈췄습니다. 입고 검수에서 이미 1개가 탈락해 창고에는 11개만 남아 있었습니다.

출고 예약 전에 실제 재고를 확인하도록 수정했습니다. 다시 실행하니 11개 중 2개가 출고 검수에서 탈락하고 9개가 정상 출고됐습니다.

이 벤치마크에서는 서로 다른 품목을 하나씩 사용해 같은 품목의 예비 재고가 없었습니다. 자동 보충 없이 입고와 출고를 한 차례씩만 실행했기 때문에 검수에서 탈락한 2개는 대체하지 않았습니다.

로봇 4대와 장애물의 상태를 한 번 갱신하는 데 **평균 0.77 ms**가 걸렸습니다. 화면을 그리는 시간은 제외했습니다.

<details>
<summary>실행 방법과 측정 조건</summary>

빌드한 실행 파일이 있는 폴더에서 PowerShell로 실행합니다.

```powershell
.\FleetFlow.exe --test
.\FleetFlow.exe --benchmark benchmark.txt
```

Intel Core i7-9700, Visual Studio 2022, Release x64 환경에서 난수 시드를 42로 고정하고 10회 실행했습니다. 매회 707틱이 걸렸고, 전체 실행에서 `sim.tick()`에 걸린 시간의 합을 전체 틱 수로 나눴습니다. 실행별 평균은 0.74~0.82 ms였습니다.

`benchmark.txt`에는 틱당 평균과 95백분위 시간, 경로 재계획 횟수, 입고·출고 검수에서 탈락한 수량과 정상 출고 수량이 기록됩니다.

</details>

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
| `--benchmark [파일]` | 입고와 출고를 차례로 실행하고 틱 계산 시간과 처리 수량을 저장 (기본 `benchmark.txt`) |
| `--console` | 문자 입력 모드 |

### 조작

| 입력 | 동작 |
| --- | --- |
| 품목 선택 → 수량 입력 → `선택 품목 입고` 또는 `선택 품목 출고` → `작업 실행` | 작업 예약과 실행 |
| 방향키 / WASD | 작업자 이동 |
| Space | 일시정지 / 재개 |
