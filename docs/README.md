# 문서 색인

이 폴더의 문서를 로보틱스 실전 프로젝트 문서화 가이드의 분류(Notion 4단계 + V&V + 포트폴리오)에 맞춰 묶은 목록입니다. 문서 내용과 위치는 그대로이고, 찾기 쉽게 분류만 했습니다.

| 분류 (가이드) | 무엇을 담나 | 이 프로젝트의 문서 |
|---|---|---|
| **1. 기획 (PRD)** | 해결할 문제, 목표, 범위, 타겟 환경 | [JANGGI_DESIGN.md 1·2장](JANGGI_DESIGN.md) (목표와 범위, 장비), [README 1장 요약](../README.md#1-한-줄-요약--시연) |
| **2. 설계 (Architecture)** | 노드 구성, 토픽/서비스 명세, 배선, 좌표계 | [JANGGI_DESIGN.md 3~5장](JANGGI_DESIGN.md) (시스템 구성·인식·위치 추정), [ARCHITECTURE.md](ARCHITECTURE.md) (제어·통신 계층), [README 2장](../README.md#2-system-architecture), [WORKSPACE_TECHNICAL_GUIDE.html](WORKSPACE_TECHNICAL_GUIDE.html) (그림 10개 기술 설명서) |
| **3. 의사결정 기록 (Decision Log / ADR)** | 안건 → 결정 → 근거 | [ARCHITECTURE.md "왜 Humble 포크 전체를 쓰지 않는가"](ARCHITECTURE.md#왜-humble-포크-전체를-쓰지-않는가), [TEST_REPORT.md "의도적으로 채택하지 않은 구성"](TEST_REPORT.md#의도적으로-채택하지-않은-구성), [TESTED_VERSIONS.md](TESTED_VERSIONS.md) (커밋 고정 이유), [DEVELOPMENT_HISTORY.html](DEVELOPMENT_HISTORY.html) (커밋별 변경 흐름) |
| **4. 기술 검증 (PoC / 실험 일지)** | 가설 → 실험 → 수치 → 결론, 폐기 사유 | [analysis/](analysis/) 아래 분석 기록 (아래 표), [SUPERTONIC_TTS.md](SUPERTONIC_TTS.md) (음성 안내 검증), [GAZEBO_CALIBRATED_SCENE.md](GAZEBO_CALIBRATED_SCENE.md) (시뮬 장면·물리 한계) |
| **5. 검증 (V&V)** | 시험 조건, 통과 기준, 측정 결과, 증빙 | [TEST_REPORT.md](TEST_REPORT.md) (Jazzy 호환성 시험: 통과 / 미채택 / 남은 실장비 검증), [TESTED_VERSIONS.md](TESTED_VERSIONS.md), [RUNBOOK.md 2장 정적 검증](RUNBOOK.md#2-정적-검증) |
| **6. 트러블슈팅** | 현상 → 원인 → 해결 → 결과 | [README 6장](../README.md#6-troubleshooting--key-issues), [RUNBOOK.md 8장 장애 확인](RUNBOOK.md#8-장애-확인), analysis/의 진단·수정 기록 (아래 표) |
| **7. 실행·재현 (GitHub)** | 설치, 빌드, 실행 명령 | [README 3~5장](../README.md#3-environment--dependencies), [RUNBOOK.md](RUNBOOK.md) |
| 참고 | 외부 자료 | [SOURCES.md](SOURCES.md) |

## analysis/ — 기술 검증·트러블슈팅 기록

| 기록 | 주제 |
|---|---|
| [arm_retuning](analysis/arm_retuning/README.md) | Gazebo 팔 제어기 재튜닝 |
| [arm_smoothing](analysis/arm_smoothing/README.md) | 팔 잔진동 추가 개선 및 그리퍼 닫힘 환산 복원 |
| [calibration_z_audit](analysis/calibration_z_audit/README.md) | 원본 4점 Z와 수평 Gazebo 배치 조사 |
| [gazebo_calibrated_scene](analysis/gazebo_calibrated_scene/) | 보정된 Gazebo 장면 캡처·검증 데이터 |
| [gazebo_dynamics_fix](analysis/gazebo_dynamics_fix/README.md) | Gazebo 흔들림·그리퍼 폐쇄 문제 조사 및 수정 |
| [gazebo_inference_diagnosis](analysis/gazebo_inference_diagnosis/README.md) | Gazebo 영상의 속도·종류 분류 진단 |
| [gazebo_physics_validation](analysis/gazebo_physics_validation/README.md) | 물리 모드 전환 검증 |
| [gazebo_piece_sizes](analysis/gazebo_piece_sizes/README.md) | Gazebo 검출 크기와 실물 기준 평균 비교 |
| [gazebo_playback_diagnosis](analysis/gazebo_playback_diagnosis/README.md) | 녹화 격자 불일치와 프레임 저하 진단 |
| [gripper_dynamics](analysis/gripper_dynamics/README.md) | RViz와 Gazebo 그리퍼 응답 차이 진단 |
| [gripper_gap](analysis/gripper_gap/README.md) | 그리퍼 공중 개도 기록 |
| [locked_wrist_validation](analysis/locked_wrist_validation/README.md) | J6 고정 경로의 오프라인 검증 |
| [normal_piece_sizes](analysis/normal_piece_sizes/README.md) | 정상 관측에서의 말 박스 크기 분산 |
| [physical_grasp_20261114](analysis/physical_grasp_20261114/README.md) | Gazebo 물리 파지·팔 떨림 수정 |
| [piece_skin_fix](analysis/piece_skin_fix/README.md) | 중형·궁 사진 스킨 가림 수정 |
| [piece_specs_validation](analysis/piece_specs_validation/README.md) | 실측 장기말 규격 적용 |
| [ui_pick_place_comparison](analysis/ui_pick_place_comparison/README.md) | UI와 직접 픽앤플레이스의 명령 차이 |
| [board_height_leveling_20261113.md](analysis/board_height_leveling_20261113.md) | 독립 4점 실측 판 높이 보정 |
| [gripper_additive_offset_20261113.md](analysis/gripper_additive_offset_20261113.md) | 그리퍼 고정 기준값 + 명령별 원호 높이 |
| [gripper_calibration_20261113.md](analysis/gripper_calibration_20261113.md) | 버니어 실측 그리퍼 보정 적용 |

## 자료 폴더
- [assets/](assets/): README 그림과 시연 GIF (`demo_real_game.gif`: 실물 대국 영상에서 로봇 동작 구간을 4배속 10초로 발췌, 사람이 나오지 않게 위쪽만 자름)
