# 매니팜 로봇 실행 환경 · `farm_project`

파프리카를 예찰하고 수확물을 선별장까지 옮기는 다중 로봇 시스템의 ROS 2 코드와 Isaac Sim 시험 환경입니다. 예찰 로봇이 수확할 위치를 찾으면 수확 로봇이 해당 위치로 이동해 작업하고, 운송 로봇이 수확물을 인계받아 선별장에 투입합니다. 실물과 시뮬레이션은 작업 메시지와 로봇별 업무 코드를 공유하고 지도·센서·장치 설정을 따로 사용합니다.

[팀 프로젝트 소개 · 실물 시연 1분 30초](../README.md) · [Isaac Sim 시연 25초](sim/runs/presentation_video_revision_v5_20261104/ManyFarm_25s_captioned.mp4) · [시뮬레이션 시험 결과](#시뮬레이션-시험-결과)

## 작업 흐름과 코드

| 단계 | 로봇이 하는 일 | 주요 ROS 2 액션 |
|---|---|---|
| 예찰 | RGB-D 영상에서 과실을 검출하고, 수확 로봇이 정차해 작업할 위치와 예상 개수를 구역별로 반환합니다. | `ScoutArea` |
| 수확 | 예찰 결과의 작업 위치로 이동합니다. 시뮬 기본 설정에서는 정차 후 팔을 구동하고 바구니 통과 수량을 집계합니다. | `HarvestTask` |
| 인계·운송 | 수확 로봇과 운송 로봇이 도킹·인계·이격 상태를 맞춘 뒤, 운송 로봇이 선별장으로 이동해 하역합니다. | `DockTransfer`, `TransportPickup`, `BucketUnload` |
| 선별·복귀 | 선별장이 투입된 과실을 색상별로 분류합니다. 로봇의 스테이션 복귀 결과는 선별 수량과 별도로 확인합니다. | `SortBatch`, `ReturnToStation` |

액션별 요청·피드백·결과 필드는 [farm_interfaces/action](robot/ros_ws/src/farm_interfaces/action)에 정의돼 있습니다. 웹 관제 화면과 서버는 [Frontend](https://github.com/Robot3FinalProject/Frontend), 터미널 관제는 [Control](https://github.com/Robot3FinalProject/Control)에서 관리합니다.

| 경로 | 내용 |
|---|---|
| [robot/ros_ws/src](robot/ros_ws/src) | 예찰·수확·운송·선별 노드, 공통 주행·도킹·위치 보정, 메시지와 실물 장치 어댑터 |
| [robot/config](robot/config) · [robot/models](robot/models) | 실물 지도·경로·장치 설정과 예찰 비전 모델 |
| [sim/ros_ws](sim/ros_ws) · [sim/assets](sim/assets) | 시뮬 launch, 가상 장치·센서, 로봇별 설정, 농장·로봇 USD 자산 |
| [sim/tools](sim/tools) · [sim/docs](sim/docs) | 구역·전체 공정 시험 도구, 실행 조건, 결과 분석 |
| [control/scripts](control/scripts) · [scripts](scripts) | 예찰 요청 클라이언트, 워크스페이스 빌드·환경 설정, 합성 데이터 생성 |

## 시뮬레이션 시작하기

**준비 환경** — ROS 2 Jazzy, Nav2, colcon, Git LFS, Isaac Sim 5.1을 실행할 Python이 필요합니다. 비전용 Python에는 CUDA를 사용할 수 있는 PyTorch와 [비전 의존성](robot/requirements-vision.txt)을 설치합니다. 아래 두 Python 경로는 각 PC의 실제 실행 파일로 바꿉니다.

저장소 최상위에서 시작합니다. USD 자산을 받은 뒤 공통 로봇 워크스페이스와 시뮬 워크스페이스를 순서대로 빌드합니다.

```bash
git lfs install
git lfs pull
cd farm_project
source /opt/ros/jazzy/setup.bash
bash scripts/build.sh sim
source scripts/env.sh sim

export FARM_ISAAC_PYTHON=/path/to/isaac-environment/bin/python
export FARM_VISION_PYTHON=/path/to/vision-environment/bin/python

ros2 launch farm_sim_runtime all.launch.py \
  project_root:="$PWD" \
  isaac_python:="$FARM_ISAAC_PYTHON" \
  vision_python:="$FARM_VISION_PYTHON" \
  harvest:=true
```

이 명령은 Isaac Sim, 예찰·수확 노드와 RViz를 띄웁니다. 기본값은 예찰만 활성화하며 수확을 추가하려면 `harvest:=true`가 필요합니다. 화면 없이 실행하려면 `headless:=true rviz:=false`를 추가합니다. 운송까지 구성할 때는 위 명령에 `transport:=true`를 추가해 가상 장치를 띄웁니다. [운송 Nav2·업무 노드](sim/ros_ws/src/farm_sim_runtime/launch/transport_navigation.launch.py)는 같은 환경을 불러온 별도 터미널에서 `ros2 launch farm_sim_runtime transport_navigation.launch.py project_root:="$PWD"`로 실행합니다. [전체 공정 시험기](sim/tools/run_single_cycle.py)는 선별 노드와 단계별 액션 호출까지 구성하며 실험 PC의 Python 절대 경로를 사용합니다.

**첫 예찰 요청** — 노드 기동 후, 두 번째 터미널에서 저장소의 `farm_project/`로 이동합니다. 첫 번째 터미널과 같은 ROS 도메인에서 다음 명령을 실행합니다.

```bash
source /opt/ros/jazzy/setup.bash
source scripts/env.sh sim
python3 control/scripts/send_scout_area.py --section SEC01
```

클라이언트는 예찰 액션의 결과로 수확 작업 목록을 받고 `runs/control/`에 로그를 남깁니다. 이 명령으로 요청하는 범위는 SEC01 예찰 한 구역입니다. [예찰·수확 실행 인자와 로그 안내](sim/docs/RUN_GUIDE_20261006.md) · [전체 공정 시험 조건](sim/docs/TEST_CONDITIONS.md)

## 실물 실행 범위

실물에서는 `bash scripts/build.sh real`과 `source scripts/env.sh real`로 로봇 워크스페이스를 준비합니다. 예찰·수확의 진입점은 각각 [scout.launch.py](robot/ros_ws/src/farm_bringup/launch/scout.launch.py), [harvest.launch.py](robot/ros_ws/src/farm_bringup/launch/harvest.launch.py)이며, 해당 장비의 드라이버와 `mode:=real project_root:="$PWD"`를 사용합니다.

| 수확 기본 설정 | 도착 후 동작 |
|---|---|
| [시뮬 설정](sim/ros_ws/src/farm_sim_config/config/harvest_task.json) | `ARRIVAL_THEN_ARM` — 정차 후 팔 수확을 실행합니다. |
| [실물 설정](robot/config/harvest/harvest_real.json) | `ARRIVAL_ONLY_NO_HARVEST` — 도착까지만 완료하며 인계도 꺼져 있습니다. 실물 시연에 사용한 팔·장치 연결은 별도로 구성합니다. |

`farm_bringup`의 `all.launch.py`, `transport.launch.py`, `sorting.launch.py`는 아직 미구현 상태여서 실행하면 오류가 납니다. 실물 수확 팔 통신은 [Jetson 연동 기록](docs/JETSON_ARM_COMMUNICATION_HANDOFF_20261018.md), HCR-3A 선별장 제어는 [sorting 저장소](https://github.com/Robot3FinalProject/sorting)를 참고하세요.

## 시뮬레이션 시험 결과

| 시험 | 확인한 결과 |
|---|---|
| [16구역 예찰·수확](sim/docs/SEC01_16_ROUND3_TEST_REPORT_20261027.md) | SEC01–16을 19회 시도해 16구역을 완료했습니다. 성공한 시도의 작업창 137개가 모두 완료됐고, 평가 대상 과실 192개 중 181개가 작업창에 포함됐습니다(94.27%). 바구니 통과 수량은 125개였습니다. |
| [예찰부터 선별·복귀까지](sim/docs/SCOUT_TO_SORT_SUCCESS_AUDIT.md) | 새 예찰로 시작해 전체 공정을 완료한 기록은 4회(SEC01·03·04·05)입니다. 기존 예찰·수확 결과를 재사용해 후속 공정을 완료한 기록은 별도 5회입니다. |
| [운송·선별 단회 시험](sim/docs/changes/ROI05_CYCLE_RESULT_20261030.md) | 예찰·수확 결과를 재사용한 SEC01 시험에서 10개를 투입해 10개를 선별했고, 운송·수확 로봇의 복귀를 확인했습니다. |

전체 공정 시험은 웹 관제를 거치지 않고 ROS 액션을 직접 호출했습니다. 완료 횟수는 작업과 복귀 성공을 집계한 값입니다. 각 실행에서 실제로 몇 개를 투입하고 선별했는지는 전체 공정 기록의 수량 표에서 확인할 수 있습니다.

[프로젝트 상태 이력](docs/PROJECT_STATE.md) · [설계 결정](docs/DECISIONS.md) · [개발 인수인계](docs/CODEX_HANDOFF.md)
