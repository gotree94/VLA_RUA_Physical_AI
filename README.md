# VLA, RUA 및 차세대 로봇 AI 기술 조사
## 대화 내용 통합 정리 · 2026-12-17

> 이 문서는 처음 질문인 “VLA와 RUA를 정리하고, 이보다 더 좋은 로봇 기술이 있는지 조사”에서 출발해, 기술 비교·최신 모델·통합 아키텍처·적용 분야·개발 로드맵까지 정리한 자료입니다.

## 이미지 자료에 관한 안내

이 문서에는 앞선 답변에서 제시한 **21개 이미지 주제**를 빠짐없이 대응시킨 기술 개념도를 포함했습니다. 이전 답변의 검색형 미리보기(AsyncImage)는 대화 화면에 표시된 이미지 자체의 원본 파일을 직접 추출할 수 없으므로, 같은 주제와 설명을 유지한 교육·연구용 개념도로 재구성했습니다. 따라서 원본 사진의 복제본이 아니라 주제별 대체 시각자료입니다.

## 목차
1. [문제의식과 용어 정리](#1-문제의식과-용어-정리)
2. [VLA와 RUA 비교](#2-vla와-rua-비교)
3. [VLA·RUA 이후의 기술](#3-vlarua-이후의-기술)
4. [주요 로봇 파운데이션 모델](#4-주요-로봇-파운데이션-모델)
5. [World Model 및 예측 기반 로봇 연구](#5-world-model-및-예측-기반-로봇-연구)
6. [통합 Physical AI 아키텍처](#6-통합-physical-ai-아키텍처)
7. [로봇 종류별 적용 전략](#7-로봇-종류별-적용-전략)
8. [하드웨어 및 개발 환경](#8-하드웨어-및-개발-환경)
9. [기술 습득 로드맵](#9-기술-습득-로드맵)
10. [참고 자료 및 최종 제안](#10-참고-자료-및-최종-제안)

---

## 1. 문제의식과 용어 정리

로봇 AI는 단순히 카메라로 물체를 인식하는 수준을 넘어, 환경을 이해하고 작업을 계획하며 실제 물리적 행동을 수행하고, 결과를 확인해 다시 계획하는 방향으로 발전하고 있습니다.

핵심 구성 요소는 다음과 같습니다.

- **Perception:** 카메라, 깊이, LiDAR, IMU, 힘·토크·촉각 등으로 환경과 로봇 상태를 인식
- **Reasoning:** 자연어 명령과 상황을 해석하고 작업을 분해
- **Prediction:** 행동 이후 환경과 물체가 어떻게 변할지 예측
- **Action:** 로봇이 실행할 동작과 궤적 생성
- **Control:** 안전하고 정밀하게 모터와 로봇을 제어
- **Learning:** 시연, 성공·실패, 피드백으로 성능 개선

### RUA 명칭에 대한 주의

앞선 대화에서는 RUA를 **Robot-Use Agent**라는 의미로 설명했습니다. 다만 RUA는 VLA처럼 학계와 산업계에서 단일하게 통일된 표준 용어라고 단정하기 어렵고, 문맥에 따라 다른 확장형으로 쓰일 수 있습니다. 따라서 본 문서에서는 “로봇의 기능·도구·API를 사용하는 에이전트형 로봇 시스템”이라는 실무적 의미로 사용합니다. 특정 논문이나 제품의 RUA를 지칭하는 경우에는 해당 출처의 정의를 별도로 확인해야 합니다.

## 2. VLA와 RUA 비교

### 2.1 VLA — Vision-Language-Action

VLA는 시각 정보와 언어 명령을 입력받아 로봇 행동을 생성하는 모델 계열입니다.

![VLA 개념도](images/01_vla.png)

- 입력: 카메라 영상, 자연어 명령, 로봇 상태
- 출력: 로봇 관절 목표, TCP 이동, 그리퍼 동작, Action Chunk 등
- 강점: 학습한 시연을 바탕으로 다양한 작업을 수행하도록 일반화
- 과제: 데이터 수집, 학습 비용, 새로운 환경에 대한 일반화, 안전성

### 2.2 RUA — Robot-Use Agent

RUA는 범용 AI 에이전트가 로봇의 기능을 도구처럼 호출하고, 작업을 분해·계획·실행하는 접근으로 설명할 수 있습니다.

![RUA 개념도](images/02_rua.png)

- 입력: 자연어 명령, 영상, 센서 및 로봇 상태
- 처리: 목표 분해, 도구 선택, API/함수 호출, 결과 확인
- 실행: ROS 2, MoveIt 2, Nav2, 로봇 제조사 API 등
- 강점: 작업 변경, 복합 명령, 도구 선택 및 오류 복구
- 과제: 추론 지연, 호출 실패, 정밀한 연속 제어의 한계

### 2.3 핵심 비교

| 항목 | VLA | RUA |
|---|---|---|
| 중심 역할 | 학습된 행동 정책 | 에이전트형 작업 지휘 |
| 입력 | 영상·언어·로봇 상태 | 언어·영상·상태·도구 결과 |
| 출력 | 행동·궤적·Action Chunk | 도구 호출·코드·목표·작업 계획 |
| 장점 | 연속적인 행동 생성 | 복합 작업과 유연한 도구 활용 |
| 한계 | 데이터와 정책 일반화 | 지연, API 신뢰성, 저수준 제어 |
| 관계 | 행동 생성 | 행동을 포함한 작업 오케스트레이션 |

**결론:** VLA와 RUA는 반드시 경쟁 관계가 아닙니다. RUA가 상위 작업을 계획하고 VLA가 실제 동작을 생성하는 식으로 결합할 수 있습니다.

## 3. VLA·RUA 이후의 기술

### 3.1 WAM — World-Action Model

![WAM 개념도](images/03_wam.png)

World-Action Model은 환경의 미래 상태를 예측하는 기능과 행동 생성을 연결하는 연구 방향입니다.

- 현재 상태와 작업 목표를 입력
- 가능한 행동 후보를 평가
- 행동에 따른 미래 상태를 예측
- 성공 가능성과 안전성을 고려해 행동 선택

VLA가 현재 관측을 바탕으로 행동을 생성하는 데 초점을 둔다면, WAM은 행동의 결과와 미래 상태를 함께 고려하는 방향입니다. 다만 WAM은 모든 로봇에 적용되는 확립된 단일 표준 제품이나 완성 기술을 뜻하지 않으며, 연구별 구현과 정의가 다를 수 있습니다.

### 3.2 World Model

![World Model 개념도](images/04_world_model.png)

로봇이 물리적 세계의 상태와 변화 규칙을 내부 표현으로 학습하고, 행동 전후의 결과를 예측하는 모델입니다.

예시:
- 물체를 밀었을 때 이동할 방향
- 물체를 잡았을 때 미끄러질 가능성
- 로봇이 이동할 때 장애물과의 충돌 가능성
- 행동에 따라 다음 관측이 어떻게 바뀔지 예측

### 3.3 강화학습 — RL / Online RL

![강화학습 개념도](images/05_rl.png)

로봇이 환경과 상호작용하면서 보상 또는 성공·실패 피드백을 통해 정책을 개선합니다.

- Behavior Cloning은 시연을 모방
- Reinforcement Learning은 보상에 따라 정책을 최적화
- Online RL은 실제 또는 시뮬레이션 경험을 추가하며 개선

실제 로봇에서는 안전한 탐색, 보상 설계, 데이터 효율성, Sim-to-Real 문제가 중요합니다.

### 3.4 Diffusion Policy / Flow Matching

![Diffusion Policy 개념도](images/06_diffusion.png)

로봇의 연속적인 동작이나 궤적을 생성하는 방법입니다. 조건 입력에 맞춰 행동 시퀀스를 생성하며, 여러 동작 후보를 표현할 수 있습니다.

### 3.5 Multimodal Embodied AI

![Multimodal Embodied AI 개념도](images/07_multimodal.png)

영상뿐 아니라 관절 위치, 힘·토크, 촉각, IMU, 음성 등 다양한 감각과 상태를 함께 활용합니다. 실제 물리 환경과 상호작용하는 로봇에서는 시각 정보만으로 알기 어려운 접촉과 힘의 상태가 중요합니다.

### 3.6 Agentic Robotics / Multi-Agent Robotics

![Multi-Agent Robotics 개념도](images/08_multiagent.png)

복수의 에이전트가 작업을 분담하고 여러 로봇이 협력해 하나의 목표를 수행합니다. 물류센터, 제조라인, 다중 이동로봇, 이동형 매니퓰레이터 등에 활용할 수 있습니다.

## 4. 주요 로봇 파운데이션 모델

아래 모델은 연구·개발 시 살펴볼 만한 대표 사례입니다. 모델의 공개 범위, 라이선스, 하드웨어 요구사항, 최신 버전 및 실제 로봇 지원 여부는 도입 전에 공식 저장소에서 확인해야 합니다.

### 4.1 π0 / π0.5 — Physical Intelligence

![π0 개념도](images/09_pi0.png)

- 범용 로봇 행동 정책 연구
- Flow Matching 기반 행동 생성
- 여러 로봇과 작업에 대한 일반화 지향
- π0.5는 새로운 환경에서의 일반화에 초점

공식 프로젝트: https://github.com/Physical-Intelligence/openpi

### 4.2 NVIDIA GR00T

![GR00T 개념도](images/10_groot.png)

- 휴머노이드 로봇 파운데이션 모델 계열
- Vision-Language 이해와 로봇 행동 생성
- NVIDIA Isaac 생태계와 연계

공식 사이트: https://developer.nvidia.com/isaac/gr00t

### 4.3 OpenVLA

![OpenVLA 개념도](images/11_openvla.png)

- 공개 연구 기반 VLA 모델
- 로봇 시연 데이터 기반 학습
- 연구 및 Fine-tuning에 활용 가능

공식 저장소: https://github.com/openvla/openvla

### 4.4 SmolVLA / LeRobot

![SmolVLA 및 LeRobot 개념도](images/12_smolvla.png)

- 경량 VLA 연구
- 저비용 로봇 데이터 수집 및 학습
- 교육·실습 및 실제 하드웨어 실험에 적합한 개발 생태계

공식 저장소: https://github.com/huggingface/lerobot

### 4.5 Gemini Robotics

![Gemini Robotics 개념도](images/13_gemini.png)

- 멀티모달 추론과 로봇 행동 연구
- 새로운 상황에 대한 이해와 적응
- 범용 로봇 지능 연구 사례

공식 사이트: https://deepmind.google/models/gemini-robotics/

## 5. World Model 및 예측 기반 로봇 연구

### 5.1 NVIDIA Cosmos

![Cosmos 개념도](images/14_cosmos.png)

Physical AI를 위한 World Foundation Model 및 데이터·시뮬레이션 생태계입니다. 실세계·합성 데이터, 환경 표현, 생성 및 평가를 로봇 개발에 연결하는 방향입니다.

공식 사이트: https://developer.nvidia.com/cosmos

### 5.2 V-JEPA 2

![V-JEPA 2 개념도](images/15_vjepa.png)

영상의 픽셀을 단순 생성하는 방식과 달리, 세계 상태에 대한 잠재 표현과 그 변화를 예측하는 접근입니다. 로봇의 계획과 행동에 활용할 가능성이 연구되고 있습니다.

공식 저장소: https://github.com/facebookresearch/vjepa2

### 5.3 DreamDojo / LingBot-VA

![DreamDojo 및 LingBot-VA 개념도](images/16_dreamdojo.png)

사람 또는 로봇의 영상·상호작용 데이터를 통해 물리적 환경과 행동 사이의 관계를 학습하는 연구 방향을 나타냅니다. 실제 로봇에 적용할 때는 예측 정확도, 행동 가능성, 제어 안정성 검증이 필요합니다.

## 6. 통합 Physical AI 아키텍처

한 가지 모델이 모든 일을 담당하도록 하기보다는 인식, 추론, 예측, 행동, 제어를 계층화하는 것을 권장합니다.

```text
사용자 / 환경 / 음성 / 자연어
              |
              v
Multimodal Perception
Vision · Language · Depth · IMU · Force · Tactile
              |
       +------+------+
       |             |
       v             v
  RUA / Agent     World Model / WAM
  작업 계획       미래 상태 예측
  도구 선택       행동 후보 평가
       |             |
       +------+------+
              |
              v
       VLA / Robot Policy
       π0 · SmolVLA · GR00T
              |
              v
    Motion Planning & Control
    ROS 2 · MoveIt 2 · Nav2 · MPC · IK
              |
              v
     Real-time Embedded Control
     STM32 · ESP32 · Motor Driver
              |
              v
           Physical Robot
              |
              +---- 센서 피드백·검증·재계획·학습 ----+
```

### 계층별 책임

1. **RUA:** 무엇을 할지 결정하고 필요한 도구를 선택
2. **World Model/WAM:** 행동 결과와 미래 상태 예측
3. **VLA:** 학습된 로봇 행동 생성
4. **ROS 2 및 모션 플래닝:** 실행 가능한 경로와 동작으로 변환
5. **STM32/ESP32:** 실시간 모터·센서·안전 제어
6. **Feedback:** 결과 확인, 오류 복구, 재계획

중요한 안전 원칙은 AI 모델이 모터 PWM이나 안전 인터록을 직접 책임지게 하지 않는 것입니다. 비상 정지, 속도·토크 제한, 충돌 감지, 안전 영역 등은 검증 가능한 제어 계층에 둡니다.

## 7. 로봇 종류별 적용 전략

### 7.1 로봇팔

![로봇팔 적용 개념도](images/17_robot_arm.png)

권장 기술:
- LeRobot 및 SmolVLA
- ACT / Diffusion Policy
- ROS 2 + MoveIt 2
- RUA 기반 자연어 작업 지시
- IK, 궤적 계획, 그리퍼 제어

### 7.2 AGV / AMR

![AGV AMR 적용 개념도](images/18_amr.png)

권장 기술:
- ROS 2 + Nav2
- LiDAR SLAM / Visual SLAM
- 장애물 인식 및 경로 계획
- World Model 기반 예측
- Agentic Task Planning

### 7.3 소형 자율주행 자동차

![소형 자율주행 자동차 적용 개념도](images/19_car.png)

권장 기술:
- Multi-camera Perception
- BEV 및 Object Detection
- 차량·보행자 궤적 예측
- World Model
- Trajectory Planning 및 차량 제어

### 7.4 이동형 매니퓰레이터

![이동형 매니퓰레이터 적용 개념도](images/20_mobile_manipulator.png)

권장 기술:
- Nav2 기반 이동
- VLA 기반 물체 조작
- MoveIt 2 기반 매니퓰레이션
- RUA 기반 작업 지휘
- Multi-Agent 기반 협업

## 8. 하드웨어 및 개발 환경

기존에 검토한 PC·Jetson·Raspberry Pi·STM32/ESP32 구성을 고려하면 다음과 같이 역할을 나누는 것이 현실적입니다.

| 플랫폼 | 권장 역할 |
|---|---|
| RTX 5090 PC | VLA/WAM 학습, 대규모 추론, 시뮬레이션, 데이터 생성 |
| Jetson Orin Nano | 경량 VLM/VLA, ROS 2, 현장 추론 |
| Jetson Nano | Tiny Vision AI, 소형 정책, 센서 처리 |
| Raspberry Pi | ROS 2, 통신, AGV/AMR 상위 제어 |
| STM32 / ESP32 | 모터 제어, 센서 처리, 실시간 안전 제어 |

Jetson Nano는 대형 최신 VLA를 그대로 실행하는 플랫폼으로 보기보다, 경량 모델·양자화·분리형 인식 및 행동 정책·ROS 2 연동을 실험하는 용도로 접근하는 것이 적절합니다. 실제 실행 가능성은 모델 크기, 메모리, 프레임률, 지연시간으로 검증해야 합니다.

## 9. 기술 습득 로드맵

### Level 1 — Robot Intelligence 기초
Vision AI → VLM → LLM → ROS 2 → Robot Kinematics

### Level 2 — Robot Learning
Teleoperation → Demonstration Dataset → Behavior Cloning → ACT → Diffusion Policy

### Level 3 — VLA
OpenVLA → SmolVLA → π0 → Robot Fine-tuning

### Level 4 — Agentic Robotics
RUA → Tool Calling → Planning → Memory → Error Recovery

### Level 5 — Predictive Robotics
World Model → WAM → Model Predictive Control → RL

### Level 6 — Advanced Physical AI
Sim-to-Real → Multi-Agent → Multi-Robot Collaboration → Autonomous Learning

**교육·개발 순서 제안:** 처음부터 대규모 VLA를 학습하기보다 로봇 데이터를 직접 수집하고, 작은 Behavior Cloning 또는 ACT 정책을 학습해 실제 하드웨어에서 검증한 뒤 VLA와 World Model로 확장합니다.

## 10. 참고 자료 및 최종 제안

### 주요 저장소와 사이트

| 자료 | 활용 |
|---|---|
| https://github.com/yueen-ma/Awesome-VLA | VLA 논문·모델 목록 |
| https://github.com/backblaze-labs/awesome-physical-ai | Physical AI 관련 프로젝트 목록 |
| https://rcl-robotics.github.io/Awesome-World-Action-Models/ | World-Action 연구 자료 |
| https://github.com/huggingface/lerobot | 로봇 데이터 수집·학습 |
| https://github.com/Physical-Intelligence/openpi | π0 계열 모델 |
| https://github.com/NVIDIA/IsaacLab | 시뮬레이션 및 강화학습 |

### 최종 기술 방향

목표는 단순한 VLA 구현이 아니라 다음 요소를 결합한 **Autonomous Physical AI**로 설정하는 것이 바람직합니다.

![Autonomous Physical AI 개념도](images/21_physical_ai.png)

- VLA: 보고 이해하고 행동
- RUA: 도구를 사용하고 작업을 지휘
- WAM: 행동 결과를 예측하고 선택
- World Model: 물리적 환경을 표현하고 변화 예측
- RL: 경험을 통해 정책 개선
- Multi-Agent: 여러 로봇과 에이전트 협력

### 우선순위 제안

1. **단기:** ROS 2 + LeRobot + SmolVLA
2. **중기:** VLA + RUA + World Model
3. **장기:** WAM + RL + Multi-Agent Physical AI

WAM을 중요한 차세대 연구 방향으로 주목하되, 실제 개발은 VLA와 World Model을 각각 구현하고 검증한 다음 통합하는 접근을 권장합니다.

---

## 부록: 용어 정리

| 약어 | 의미 |
|---|---|
| VLA | Vision-Language-Action |
| RUA | 본 문서에서는 Robot-Use Agent라는 실무적 의미로 사용 |
| WAM | World-Action Model |
| VLM | Vision-Language Model |
| RL | Reinforcement Learning |
| BC | Behavior Cloning |
| ACT | Action Chunking with Transformers |
| MPC | Model Predictive Control |
| IK | Inverse Kinematics |
| SLAM | Simultaneous Localization and Mapping |
| BEV | Bird's-Eye View |
| Sim-to-Real | 시뮬레이션에서 실제 로봇으로 기술 이전 |
| AMR | Autonomous Mobile Robot |
| V-JEPA | Video Joint Embedding Predictive Architecture |

> **주의:** 본 문서는 기술 탐색과 개발 기획을 위한 정리 자료입니다. 모델 버전, 라이선스, 성능, 하드웨어 지원 여부는 실제 도입 시 공식 문서와 최신 논문을 기준으로 재검증해야 합니다.
