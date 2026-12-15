# 두산 E0509 장기 로봇 — 사람 ↔ 로봇 장기 대국 · ROS 2 Jazzy · Gazebo 시뮬

> 이 README는 로보틱스 실전 프로젝트 문서화 가이드의 6대 목차(요약·시연 → 아키텍처 → 환경 → 설치 → 실행 → 문제 해결) 순서로 정리되어 있습니다. 설계·검증·의사결정 기록은 [docs/README.md](docs/README.md)에서 분류별로 찾을 수 있습니다.

## 1. 한 줄 요약 & 시연

![실물 대국 시연: 로봇이 말을 집어 옮기는 장면 (4배속, 10초)](docs/assets/demo_real_game.gif)

두산 협동로봇 **E0509**와 ROBOTIS **RH-P12-RN-A** 그리퍼로 사람과 장기를 둡니다. 사람이 판에 말을 두면 로봇이 카메라로 판을 읽고, 엔진(Fairy-Stockfish)으로 수를 정한 다음, 직접 말을 집어 옮깁니다. 잡은 말은 판 밖 묘지로 치웁니다.

- **실물 대국:** RealSense D455F 카메라 → YOLO 말 검출 + CNN 종류 분류 → 판 상태 → 엔진 → 로봇 집기·놓기.
- **시뮬레이션 (Gazebo):** 같은 UI와 같은 인식 모델을 Gazebo가 렌더링한 카메라 영상에 그대로 씁니다. 판·말·로봇·그리퍼가 물리 엔진으로 움직입니다(가상 부착 없음).
- **보정 도구:** 장기판 네 모서리를 카메라 픽셀과 그리퍼 끝 위치로 찍어 카메라 ↔ 로봇 좌표를 맞춥니다. 조그·그리퍼·홈 패널이 같은 창에 있습니다.

![Gazebo 영상으로 실행한 대국 UI](docs/assets/gazebo_game_ui.png)

*Gazebo 카메라 영상에서 32개 말을 검출·분류해 판에 할당한 화면 (2026-12-02, GPU 없는 노트북에서 실행)*

---

## 2. System Architecture


```
 ┌─────────── 카메라 (RealSense D455F / Gazebo 렌더링 카메라) ───────────┐
 │                         RGB 1280×720                                    │
 └───────────────────────────────┬─────────────────────────────────────────┘
                                 ▼
 ┌──────────────────────── 대국 UI (janggi/realtime_ui) ─────────────────────────┐
 │ YOLO 말 검출 ─► 말 추적(ID 유지) ─► CNN 종류 분류(비동기) ─► 교차점 할당       │
 │       ─► 최근 프레임 다수결로 판 안정화 ─► 화면 방해(손·팔) 감지               │
 │                                                                                │
 │ 사람 수 확인([착수 완료] 또는 자동 착수 인식) ─► 판 → FEN ─► Fairy-Stockfish │
 │                                                                                │
 │ 로봇 수 실행: 잡을 말 집기 → 묘지 → 내 말 집기 → 목표 교차점 → 관찰 자세       │
 └───────────────────────────────┬────────────────────────────────────────────────┘
                                 │ dsr_msgs2 서비스 (move_joint / move_line …)
                                 │ /dsr01/gripper/position_cmd (Int32 0~700)
                                 ▼
 ┌──────────── 로봇 드라이버 (e0509_gripper_description bringup) ────────────┐
 │ mode:=real  → 실제 E0509 제어기 (예: 110.120.1.50:12345)                     │
 │ mode:=virtual → DRCF 에뮬레이터(Docker) → Gazebo 물리 로봇이 관절 목표를 따름 │
 └──────────────────────────────────────────────────────────────────────────────┘
```

한 수가 진행되는 흐름:

```
1. 사람이 두고 [착수 완료](Space)  ─ 또는 ─  자동 착수 인식 모드: 판 변화가 3초 유지되면 자동 확정
2. 판 읽기   카메라 → YOLO → 교차점 할당 → 최근 8프레임 다수결  (판 + 칸별 말 중심 픽셀)
3. 엔진      판 → FEN → Fairy-Stockfish → 로봇의 수 (잡을 수 있는 궁이 있으면 그 수를 우선)
4. 로봇      잡는 수: 상대 말 집기 → 판 밖 묘지에 놓기
             내 말 집기 → 목표 교차점에 놓기
             (집기는 항상 검출된 말 중심을 카메라-로봇 보정으로 base 좌표로 바꿔서 사용)
5. 관찰 자세  홈으로 돌아가 카메라 시야를 비키고, 새 영상으로 결과 확인 → 사람 차례
```

| 역할 | 파일 |
|---|---|
| 대국 UI (인식·판·게임·로봇 패널) | [`janggi/realtime_ui/app.py`](janggi/realtime_ui/app.py) |
| 말 검출·분류·교차점 할당 | [`janggi/piece_detection/`](janggi/piece_detection/) (`detector.py`, `classifier.py`, `board_mapping.py`) |
| 픽셀 → 로봇 base 좌표 | [`janggi/piece_detection/world.py`](janggi/piece_detection/world.py) (`CameraToBase`) |
| 장기 규칙, 사람 수 추론 | [`janggi/realtime_ui/rules.py`](janggi/realtime_ui/rules.py), [`automatic_turn.py`](janggi/realtime_ui/automatic_turn.py) |
| 대국 진행 로직 (GUI 무관) | [`src/janggi/robot_game/session.py`](src/janggi/robot_game/session.py) |
| 엔진 래퍼 (UCI, 판 ↔ FEN) | [`src/janggi/engine/fairy.py`](src/janggi/engine/fairy.py) |
| 집기·놓기 실행 | [`src/janggi_pick_place2/`](src/janggi_pick_place2/) (ROS 2 패키지, 설정 `config/pick_place.yaml`) |
| 카메라 ↔ 로봇 보정, 조그 | [`src/janggi/calibration/calibrate_board.py`](src/janggi/calibration/calibrate_board.py) |
| Gazebo 장면(판·말·카메라·물리 로봇) | [`src/janggi/robot_game/sim_gazebo.launch.py`](src/janggi/robot_game/sim_gazebo.launch.py), [`gazebo_scene.py`](src/janggi/robot_game/gazebo_scene.py), [`physics_robot.py`](src/janggi/robot_game/physics_robot.py) |
| 음성 안내 | [`janggi/realtime_ui/speech.py`](janggi/realtime_ui/speech.py) (미리 만든 한국어 음성, [docs/SUPERTONIC_TTS.md](docs/SUPERTONIC_TTS.md)) |

### 폴더 구성
```
janggi/                       Python 애플리케이션 (colcon 빌드 대상 아님, 전용 venv 사용)
  realtime_ui/                대국 UI · 실시간 인식 · 로봇 대국 패널  (run.sh로 실행)
  piece_detection/            YOLO 검출, CNN 분류, 판 매핑, 픽셀→base 변환
  cam_visualizer/             RealSense 포인트 클라우드 확인 도구
  setup_venv.sh               인식용 venv 생성
src/
  doosan-robot2/              공식 Doosan Jazzy 드라이버 (submodule, Flange Serial 패치 적용)
  e0509_gripper_description/  E0509 + RH-P12 그리퍼 URDF·bringup (submodule)
  RH-P12-RN-A/                ROBOTIS 그리퍼 패키지 (submodule)
  janggi_pick_place2/         집기·놓기 실행기 (ROS 2 패키지)
  janggi_tcp_test/            TCP 확인용 패키지
  janggi/
    calibration/              카메라 ↔ 로봇 4점 보정, 조그 패널 → config/calibration.yaml
    action/                   move_abs(x,y,z), move(판 좌표) 등 이동 함수
    engine/                   Fairy-Stockfish 받기(get_engine.sh)와 래퍼
    robot_game/               대국 세션, Gazebo 장면·런치·월드
models/                       YOLO 가중치(*.pt), 말 분류 CNN(piece_classifier_*)
tools/                        녹화, 데이터셋 라벨링, 분류기 학습, 평가, 그리퍼 높이 보정 도구
docs/                         구성·실행·설계 문서, 기술 설명서(HTML), 분석 결과
patches/                      Doosan Jazzy 드라이버용 Flange Serial 패치
scripts/                      설치·빌드·점검 스크립트
```

### 대국 규칙과 진행
- 기본은 **사람 = 초(파랑, 먼저 둠)**, **로봇 = 한(빨강)** 입니다. `--human-side red`로 바꿀 수 있습니다.
- 판은 인식 결과를 **검증 없이 그대로** 게임 판으로 씁니다. 로봇 수가 이상하면 먼저 화면의 인식 결과를 확인합니다.
- 로봇 동작 중 오류가 나면 판을 손으로 바로잡고 `인식된 판으로 맞추기` → `착수 완료`를 누르면 로봇 차례부터 다시 합니다.
- 상대 궁을 잡을 수 있거나 외통이 되면 로봇이 궁을 묘지로 옮기고 승리를 표시합니다(음성 안내 포함).
- 묘지에 놓을 때는 그리퍼를 두 번 엽니다(말이 손가락에 붙어 따라오지 않도록).
- `로봇 정지`는 즉시 멈추고 자동 착수 모드도 끕니다.

---

## 3. Environment & Dependencies

| | |
|---|---|
| 환경 | Ubuntu 24.04 · ROS 2 **Jazzy** · Gazebo Harmonic · Python 3.12 |
| 로봇 | Doosan **E0509** (공식 Jazzy 드라이버 + DRCF 3.0 에뮬레이터) + RH-P12-RN-A 그리퍼 (Tool Flange Serial, Modbus RTU) |
| 카메라 | Intel RealSense **D455F** (RGB만 사용, depth는 보정 교차검증에만) |
| 인식 | YOLO 말 위치 검출 + MobileNetV3 종류 분류(14종: 초/한 × 차·마·상·사·포·졸(병)·궁) |
| 엔진 | Fairy-Stockfish largeboard (`variant janggi`) |

### 공식 저장소에서 가져다 쓰는 것
| 저장소 | 어떻게 쓰나 |
|---|---|
| [`doosan-robotics/doosan-robot2`](https://github.com/doosan-robotics/doosan-robot2) (jazzy) | 공식 드라이버·에뮬레이터. 그리퍼 시리얼용 `FlangeSerialOpen/Close` 서비스만 패치 |
| [`fhekwn549/e0509_gripper_description`](https://github.com/fhekwn549/e0509_gripper_description) | E0509 + RH-P12 URDF와 `bringup.launch.py` |
| [`ROBOTIS-GIT/RH-P12-RN-A`](https://github.com/ROBOTIS-GIT/RH-P12-RN-A) | 그리퍼 설명·메시 |
| [Fairy-Stockfish](https://github.com/fairy-stockfish/Fairy-Stockfish) | 장기 엔진 (`get_engine.sh`가 바이너리를 받음, 저장소에는 없음) |

submodule은 커밋 SHA로 고정합니다. 검증한 버전은 [docs/TESTED_VERSIONS.md](docs/TESTED_VERSIONS.md)에 있습니다.

---

## 4. Installation & Build


```bash
git clone --recursive https://github.com/ddoyo88/doosan_janggi_ws.git ~/doosan_janggi_ws
cd ~/doosan_janggi_ws
./scripts/install_host_ubuntu_24_04.sh   # apt 패키지 (sudo 암호 입력)
./scripts/bootstrap_workspace.sh         # submodule, 패치, rosdep, colcon build
source /opt/ros/jazzy/setup.bash
source ~/doosan_janggi_ws/install/setup.bash
./scripts/verify_workspace.sh ~/doosan_janggi_ws
./scripts/pull_emulator.sh               # 시뮬용 DRCF 에뮬레이터 Docker 이미지
```

- 이 저장소 자체가 colcon 워크스페이스입니다. `bootstrap_workspace.sh`는 submodule 초기화, `patches/doosan-jazzy-flange-serial.patch` 적용(이미 적용됐으면 건너뜀), rosdep, colcon build를 합니다.
- 설치 스크립트는 일반 사용자로 실행하고, 요청될 때 sudo 암호를 입력합니다. 실행 전에 내용을 확인하세요. Docker 그룹 가입은 사실상 root 권한이라 자동으로 하지 않습니다.
- `janggi/`, `src/janggi/` 아래 Python 도구는 `COLCON_IGNORE`가 있어 빌드 대상이 아니고, 각자의 `run.sh`로 실행합니다.

### 새 터미널을 열 때마다
```bash
source /opt/ros/jazzy/setup.bash
source ~/doosan_janggi_ws/install/setup.bash
```

---

## 5. How to Run (Simulation / Real)

### 5-1. 시뮬레이션 (Gazebo)


설치(4장)를 마친 뒤 터미널 두 개를 씁니다.

```bash
# 터미널 1: 가상 드라이버(에뮬레이터 Docker) + Gazebo + 판·말·카메라 장면
cd ~/doosan_janggi_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch src/janggi/robot_game/sim_gazebo.launch.py
```

로그에 `Rendered scene ready.`가 나오면 준비된 것입니다(약 30초~1분).

```bash
# 터미널 2: 대국 UI (ROS 환경은 run.sh가 불러옵니다)
cd ~/doosan_janggi_ws/janggi
./realtime_ui/run.sh --source gazebo --model-mode hybrid --robot
```

1. 오른쪽 아래 상태줄에 `종류 32/32`, `판 할당 32`가 나올 때까지 기다립니다.
2. 오른쪽 **로봇 대국** 패널에서 `대국 시작 (인식된 판)`을 누릅니다.
3. Gazebo에서 사람 쪽 말을 옮기고(마우스로 끌거나 외력), 인식이 갱신되면 `착수 완료 (Space)`를 누릅니다.
4. 로봇이 수를 두고 관찰 자세로 돌아오면 다시 3번.

- 옵션: `--human-side red`(사람이 한), `--no-motion`(로봇은 움직이지 않고 엔진 수만 표시), `--movetime 3000`(엔진 생각 시간 ms), `gpu:=nvidia`(launch, NVIDIA PRIME 렌더링)
- ⚠️ 실제 로봇 드라이버와 시뮬을 동시에 켜지 마세요. 둘 다 `dsr01` 이름을 써서 명령이 어디로 갈지 보장되지 않습니다.

#### GPU 없는 PC에서 실행할 때

DRCF 에뮬레이터가 CPU 코어 4개를 쓰고 인식도 CPU로 돌면 UI 인식이 초당 1장 아래로 떨어집니다. 이때는 아래 두 옵션을 늘려 줍니다.

```bash
./realtime_ui/run.sh --source gazebo --model-mode hybrid --robot \
  --obstruction-window 15 --unknown-result-max-age 10
```

| 옵션 | 기본 | 왜 필요한가 |
|---|---|---|
| `--obstruction-window` | 2초 | 화면 안정 판정에 이 시간 안의 프레임 3장이 필요합니다. 0.3 FPS면 2초 안에 3장이 안 모여 계속 `안정 확인 중`에 머뭅니다 |
| `--unknown-result-max-age` | 0.5초 | 아직 종류가 없는 말(`알`)의 분류 결과를 관측 후 이 시간 안에 받아야 씁니다. 느린 PC에서는 결과가 늘 늦어 `종류 0/32`로 남습니다 |

Intel i5 CometLake-U 노트북(내장 그래픽, CPU 전용 torch)에서 위 옵션으로 32개 말 분류까지 확인했습니다. 다만 이 속도에서는 로봇 동작 후 관찰 단계에서 `안정된 로봇 작업용 새 카메라 프레임을 받지 못했습니다` 오류가 날 수 있으므로, 실제 대국 진행은 NVIDIA GPU가 있는 PC를 권장합니다.

자세한 시뮬 설정·물리 한계·카메라 보정은 [docs/GAZEBO_CALIBRATED_SCENE.md](docs/GAZEBO_CALIBRATED_SCENE.md), [src/janggi/robot_game/README.md](src/janggi/robot_game/README.md)를 참고하세요.

### 5-2. 실물 대국 (사람 ↔ 로봇)


#### 처음 1회 준비
```bash
cd ~/doosan_janggi_ws
./janggi/setup_venv.sh              # 인식용 venv (torch CUDA 포함 약 6 GB)
./src/janggi/engine/get_engine.sh   # Fairy-Stockfish → src/janggi/engine/bin/fairy-stockfish
```
그리고 5-3 보정을 끝내 `src/janggi/calibration/config/calibration.yaml`이 있어야 합니다.

#### 매번 하는 순서
1. 시뮬레이터(`sim_gazebo.launch.py`, `mode:=virtual`, 에뮬레이터 컨테이너)는 **켜지 않습니다**.
2. 터미널 1 — 실제 로봇 드라이버:
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/doosan_janggi_ws/install/setup.bash
   ros2 launch e0509_gripper_description bringup.launch.py \
     mode:=real host:=110.120.1.50 port:=12345 name:=dsr01
   ```
   로그에 `Serial port opened`가 나오면 그리퍼까지 준비된 것입니다.
3. 터미널 2 — 대국 UI:
   ```bash
   cd ~/doosan_janggi_ws/janggi
   ./realtime_ui/run.sh --model ../models/weights_14class.pt --robot --robot-vel 30    # 사람 초, 로봇 한. 처음에는 천천히
   ./realtime_ui/run.sh --model ../models/weights_14class.pt --robot --human-side red  # 사람 한
   ./realtime_ui/run.sh --model ../models/weights_14class.pt --robot --no-motion       # 로봇은 움직이지 않고 엔진 수만 표시
   ```
4. `대국 시작 (인식된 판)` → 사람이 두고 `착수 완료 (Space)` → 로봇이 두고 홈 자세로 복귀 → 반복.
   `자동 착수 인식 모드 (3초)`를 켜면 판 변화를 보고 3초 뒤 자동으로 착수를 확정합니다.
5. 종료: 터미널 2에서 창을 닫고, 터미널 1에서 Ctrl+C.

현재 기본 비전 모델 `models/weights.pt`는 말 위치만 검출하므로, 실물 대국은 14클래스 모델(`weights_14class.pt`)이나 `--model-mode hybrid`(위치 검출 + CNN 분류)를 씁니다.

#### 로봇 단독 명령 (점검용)
```bash
# 팔 이동
ros2 service call /dsr01/motion/move_joint dsr_msgs2/srv/MoveJoint \
  "{pos: [30.0, 0.0, 90.0, 0.0, 90.0, 0.0], vel: 30.0, acc: 30.0}"
# 그리퍼
ros2 service call /dsr01/gripper/open std_srvs/srv/Trigger
ros2 service call /dsr01/gripper/close std_srvs/srv/Trigger
ros2 topic pub /dsr01/gripper/position_cmd std_msgs/msg/Int32 "{data: 350}" --once
```

### 5-3. 보정 (실물)


카메라와 판이 고정된 상태에서 한 번 합니다. 판이나 카메라를 옮기면 다시 합니다.

```bash
# 터미널 1: 로봇 드라이버 (5-2 "매번 하는 순서"의 2번)
# 터미널 2:
cd ~/doosan_janggi_ws/src/janggi/calibration
./setup_venv.sh          # 처음 한 번
./run.sh                 # 보정 (카메라 + 조그/그리퍼/홈 패널) → config/calibration.yaml
./run.sh --jog-only      # 카메라 없이 로봇 패널만
```

| 순서 | 할 일 | 왜 필요한가 |
|---|---|---|
| 1. 카메라 점 | 화면에서 판 모서리 점을 클릭(확대창, 방향키 1 px 이동) → `SPACE` | 화면 ↔ 판 대응 |
| 2. 로봇 점 | 조그(`W/S/A/D/R/F`, 속도 `1~6`)로 그리퍼 끝을 같은 점에 맞춤(그리퍼 650) → `SPACE` | 판 ↔ 로봇 base 대응 |
| 3. 네 번 반복 | **좌상단 → 우상단 → 우하단 → 좌하단** | |
| 4. 계산·저장 | PnP로 카메라 자세 `T_base_camera`와 판 평면을 구해 저장. 점별 잔차(mm)·재투영 오차(px)가 크면 `U`로 되돌려 다시 찍음 | 이후 픽셀 → base 변환은 광선과 판 평면의 교점으로 계산 (depth 불필요) |
| 5. 검증 | 저장 후 판 안쪽 점을 클릭하고 팁을 대어 `SPACE` → 차이 확인 | |

- 장기판(무늬 없는 나무)에서는 D455F depth가 거의 안 잡혀서 보정에 depth를 쓰지 않습니다. 1 px 오차가 판 위에서 약 1 mm입니다.
- 확인: `src/test/run_move_example.sh --dry-run`으로 좌표만 보고, `--vel 50`으로 교차점을 차례로 짚어 봅니다.
- 그리퍼 높이·개도 보정: [tools/GRIPPER_HEIGHT_CALIBRATION.md](tools/GRIPPER_HEIGHT_CALIBRATION.md), 집기·놓기 값: [src/janggi_pick_place2/README.md](src/janggi_pick_place2/README.md)

---

## 6. Troubleshooting & Key Issues


| 증상 | 원인 | 대응 |
|---|---|---|
| UI 상태줄이 계속 `안정 확인 중`, `종류 0/32` | 인식이 너무 느림 (GPU 없음, 에뮬레이터가 CPU 점유) | 5-1 "GPU 없는 PC에서 실행할 때" 옵션 사용 |
| `Package 'e0509_gripper_description' not found` | 이 워크스페이스의 `install/setup.bash`를 source하지 않음 | 4장 "새 터미널을 열 때마다" |
| `ModuleNotFoundError: rclpy` | 다른 venv의 python3이 잡힘 | `run.sh`로 실행 |
| 드라이버 `RT data is stale`가 계속 늘어남 | PC ↔ 로봇 네트워크 끊김 | 유선 랜 권장. 복구 후 드라이버만 다시 실행 |
| 보정 화면 `CAMERA LOST` | 카메라 USB 순간 끊김 | USB 3 포트에 직접, 짧은 케이블로 연결 |
| 로봇 수가 이상함 | 인식된 판이 실제와 다름 | 화면 인식 결과·조명 확인, 판을 바로잡고 `인식된 판으로 맞추기` |

더 많은 장애 대응은 [docs/RUNBOOK.md](docs/RUNBOOK.md)에 있습니다.

---

## 7. 더 자세한 문서

- [docs/README.md](docs/README.md): 문서 색인 (기획 · 설계 · 의사결정 · 기술 검증 · V&V · 트러블슈팅 분류)
- [docs/WORKSPACE_TECHNICAL_GUIDE.html](docs/WORKSPACE_TECHNICAL_GUIDE.html): 발표용 기술 설명서. 전체 동작, 비전·추적·좌표 보정·로봇 제어, ROS 패키지 37개와 주요 도구를 그림 10개로 정리 (브라우저에서 오프라인으로 열림)
- [docs/DEVELOPMENT_HISTORY.html](docs/DEVELOPMENT_HISTORY.html): 커밋별 변경 흐름과 실제 실행 화면
- [docs/RUNBOOK.md](docs/RUNBOOK.md): 실행 순서와 장애 대응 ([9장 장기 보정·이동 도구](docs/RUNBOOK.md#9-장기-보정이동-도구))
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): 통신 계층
- [docs/JANGGI_DESIGN.md](docs/JANGGI_DESIGN.md): 장기 대국 애플리케이션 설계
- [docs/GAZEBO_CALIBRATED_SCENE.md](docs/GAZEBO_CALIBRATED_SCENE.md): Gazebo 장면, 카메라 보정, 물리 한계
- [janggi/realtime_ui/README.md](janggi/realtime_ui/README.md): UI 기능 전체 (노출 조절, 자동 착수, 추적, 로그)
- [src/janggi/robot_game/README.md](src/janggi/robot_game/README.md): 대국 진행, 집기·놓기 파라미터, 관측 오류 복구
- [tools/README.md](tools/README.md): 녹화, 데이터셋, 분류기 학습·평가 도구
- [docs/TEST_REPORT.md](docs/TEST_REPORT.md), [docs/TESTED_VERSIONS.md](docs/TESTED_VERSIONS.md): 시험 결과와 검증 버전
