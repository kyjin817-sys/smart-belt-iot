# Smart Belt — 근로자 사각지대 사고 예방을 위한 저전력 웨어러블 감지 시스템

**하중 인지 센서와 온디바이스 XGBoost 기반 능동형 안전 벨트**

중량물을 몸 앞에 들고 걸을 때 발밑이 보이지 않아 생기는 넘어짐·부딪힘 사고를 줄이기 위한 웨어러블 안전 장치입니다. 벨트에 단 센서로 하중, 보행 상태, 전방 거리, 바닥 상태를 읽고, Raspberry Pi Pico 안에서 XGBoost 모델이 위험 여부를 판단해 부저와 진동으로 알립니다.

> 가천대학교 「스마트공장 IoT시스템 설계 및 실습1」 4인 팀 프로젝트 (2026-1학기)
>
> 프로젝트 보고서와 시연 자료를 정리한 저장소입니다. 펌웨어와 학습 코드는 포함되어 있지 않습니다.

**내 역할**
- AI 비전 카메라(HuskyLens) 연결과 센서 모듈 조립
- 실험 데이터 수집
- 연구 배경과 기술 자료 조사
- 최종 보고서 작성 전반 (연구 배경, 시스템 설계 과정, 실험 결과·성능 분석 정리)

<p align="center">
  <img src="images/wearing_front.png" width="40%">
  <img src="images/wearing_back.png" width="40%">
</p>

### 시연

| 전방 돌출 장애물 접근 | 내리막(하향 계단) 진입 |
|---|---|
| ![돌출 장애물 시연](images/gif/obstacle_hazard.gif) | ![내리막 시연](images/gif/downhill_hazard_1.gif) |

GIF에는 소리가 없습니다. 부저 경보음과 대시보드 화면은 아래 [시연 영상](#시연-영상)의 mp4에서 볼 수 있습니다.

## 문제 정의

- 상자를 몸 앞에 들고 이동하면 **전방 하단 시야가 가려져** 발밑 장애물, 하향 단차(계단·내리막), 돌출물을 늦게 알아차림
- 국내 산업재해 147,130명 중 넘어짐 28,606명, 부딪힘 10,051명 (한국산업안전보건공단 통계)
- 기존 장비의 한계
  - 초음파·IR 센서 벨트: 바닥이 꺼지는 **음성 장애물(Negative Obstacle)** 감지가 어려움
  - 클라우드 기반 스마트 헬멧: 공장 내 통신 음영 지역에서 지연·끊김 발생
  - 상시 경보 방식: 경보가 너무 잦아 작업자가 무시하게 되는 **알람 피로(Alarm Fatigue)**

→ **중량물을 들고 걷는 중일 때만** 위험 판단을 켜고, 기기 안에서 바로 추론해 실제 위험일 때만 경보를 울리는 구조를 설계함

## 시스템 구성

![블록 다이어그램](images/architecture.png)

듀얼 MCU 구조로 센서 처리부와 경보부를 나눔.

| 구분 | 부품 | 역할 |
|---|---|---|
| 메인 제어부 (Pico A, 허리 앞) | Raspberry Pi Pico WH | 센서 수집, 피처 계산, XGBoost 추론, Soft-AP |
| 하중 센서 | DF9-40 압력센서 (20kg) | 벨트를 통해 복부에 전달되는 압박 하중으로 운반 상태 판단 |
| 모션 센서 | MPU-6050 6축 IMU | 보행·정지 판단, 가속도 변화량, 자이로 크기 |
| 거리 센서 | VL53L1X ToF | 전방 하단 거리(mm), 슬라이딩 윈도우 분산 |
| 비전 센서 | HuskyLens | 평탄로 / 돌출 장애물 / 하향 단차를 객체 ID로 반환 |
| 경보부 (Pico B, 어깨끈) | Raspberry Pi Pico WH + 부저 + 진동모터 | UDP로 위험 플래그를 받아 청각·촉각 경보 |
| 전원 | LiPo 3.7V 500mAh → TP4056 → MT3608(5V 승압) | 충전·과방전 보호, 정전압 공급, 공통 접지 |

- 통신: Pico A가 Soft-AP로 동작하고 Pico B가 접속, **상태 플래그 1바이트만 UDP로 전송**해 경보 지연을 ms 단위로 유지
- 버스: ToF·HuskyLens는 I2C 400kHz, IMU는 UART 115200bps
- 샘플링: 50Hz (20ms 주기)

<p align="center"><img src="images/pinmap.png" width="80%"></p>

## 위험 판단 알고리즘

1. **하중·보행 인터록**: 압력센서 하중과 IMU 움직임을 함께 보고 "무거운 물건을 들고 걷는 중"일 때만 비전 판단을 활성화
2. **피처 계산**: 가속도 크기 `|A| = √(Ax²+Ay²+Az²)`, 변화량 `ΔA = ||A(t)| − |A(t−1)||`, ToF 윈도우 분산 `tof_var`
3. **3단계 캐스케이드 추론**

<p align="center"><img src="images/cascade.png" width="50%"></p>

| 단계 | 내용 |
|---|---|
| 1단계 압력 게이트 | 압력 ≤ 0.05kg이면 물체 미감지로 보고 정상 반환 |
| 2단계 XGBoost | 8개 피처로 위험 확률 계산, 임계값 0.40과 비교 |
| 3단계 경보 분기 | 위험이면 `husky_id`로 하향 단차 / 돌출 장애물을 나눠 경보 |

입력 피처 8개: `pressure_kg`, `husky_id`, `gyro_mag`, `delta_a`, `tof_mm`, `accel_z`, `accel_x`, `tof_var`

## 데이터와 모델

- 수집: 50Hz 다중 센서 시계열, **15,077행 × 13열**, 결측 없음
- 라벨: Static·Safe → 안전(0) / Positive(돌출 장애물)·Negative(하향 단차) → 위험(1)
- 분할: 층화 분할 후 **학습 데이터에만 증강**(Split-then-Augment) — Gaussian Noise, Scale Jitter
  - 학습 12,061 → 14,402행 (안전 7,201 / 위험 7,201), 테스트 3,016행은 원본 그대로
- 피처 분리력(Cohen's d): `pressure_kg` 1.36, `husky_id` 0.65만 의미 있는 분리력을 보임

<p align="center"><img src="images/cohens_d.png" width="60%"></p>

### Pico에 올리기 위한 모델 경량화

학습한 트리를 순수 Python if-else 코드로 바꿔 Pico에서 외부 라이브러리 없이 추론함. MicroPython이 불러올 수 있는 파일 크기를 100KB로 잡고 트리 수·깊이를 조정함.

- 처음엔 용량을 너무 아껴 트리 10개·깊이 4·피처 4개로 만들었고, 정확도 0.7487, 안전 재현율 0.5885로 과소적합
- 들여쓰기를 4칸 → 1칸으로 줄여 같은 모델(트리 70·깊이 5) 파일이 115.1KB → 63.9KB로 약 44% 감소
- 부스팅 단계별로 보면 정확도가 30트리까지 빠르게 오르고 70트리(0.915)에서 수렴
- 최종: **트리 70개 · 깊이 5 · 피처 8개, 배포 크기 69.4KB**

<p align="center"><img src="images/model_size_tradeoff.png" width="70%"></p>

## 결과

원본 테스트셋 3,016행, 임계값 0.40 기준

| 클래스 | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Safe | 0.9170 | 0.8733 | 0.8946 | 1,215 |
| Hazard | 0.9172 | **0.9467** | 0.9317 | 1,801 |
| Accuracy | | **0.9171** | | 3,016 |

- 위험 1,801건 중 1,705건 탐지 (미탐지 96건), 안전 1,215건 중 오경보 154건
- 기존 축소 모델 대비 정확도 0.7487 → 0.9171, 오경보 500 → 154건으로 **오경보와 미탐지가 함께 감소**
- 피처 중요도 상위: `pressure_kg` 0.35, `husky_id` 0.24 (합계 약 59%)로 분리력 분석과 일치
- 임계값 0.30이면 위험 재현율 96.8%까지 올릴 수 있지만 안전 재현율이 82.5%로 떨어짐. 0.40이 정확도 최대 지점

<p align="center">
  <img src="images/confusion_matrix.png" width="32%">
  <img src="images/threshold_tradeoff.png" width="32%">
  <img src="images/feature_importance.png" width="32%">
</p>

## 실증 실험

가천대학교 스마트팩토리 실험실 앞 복도와 양 끝 하향 계단에서, Smart Belt를 차고 5~10kg 박스를 들어 발밑이 보이지 않는 상태로 걸으며 검증함.

| 실험 | 조건 | ToF | 객체 ID | 판단 | 경보 |
|---|---|---|---|---|---|
| 1. 돌출 장애물 | 평지 정상 보행 | 1200~1400mm | ID3 | SAFE | 없음 |
| | 장애물 접근 | ~1000mm | ID2 | POSITIVE | 진동+부저 |
| 2. 하향 단차 | 평지 정상 보행 | 1200~1400mm | ID3 | SAFE | 없음 |
| | 내리막·계단 진입 | 2000mm~ | ID1 | NEGATIVE | 진동+부저 |
| 3. 정지 시 차단 | 박스를 내려놓음 (하중 ≤ 0.2kg) | — | — | SAFE | 즉시 해제 |

### 시연 영상

| 상황 | 현장 촬영 | 대시보드 화면 |
|---|---|---|
| 평지, 물체 없음 (안전) | [flat_safe.mp4](demo/camera/flat_safe.mp4) | [flat_safe.mp4](demo/dashboard/flat_safe.mp4) |
| 전방 물체 있음 (위험) | [obstacle_hazard.mp4](demo/camera/obstacle_hazard.mp4) | [obstacle_hazard.mp4](demo/dashboard/obstacle_hazard.mp4) |
| 내리막 접근 전 (안전) | [downhill_safe_1.mp4](demo/camera/downhill_safe_1.mp4), [downhill_safe_2.mp4](demo/camera/downhill_safe_2.mp4) | [downhill_safe.mp4](demo/dashboard/downhill_safe.mp4) |
| 내리막 진입 (위험) | [downhill_hazard_1.mp4](demo/camera/downhill_hazard_1.mp4), [downhill_hazard_2.mp4](demo/camera/downhill_hazard_2.mp4) | [downhill_hazard.mp4](demo/dashboard/downhill_hazard.mp4) |

## 대시보드

Flask + Socket.IO 기반 웹 화면 두 개를 만듦.

- `collect.html`: 실시간 센서 차트를 보며 버튼으로 Safe/Positive/Negative 라벨을 붙이고 CSV로 내려받는 데이터 수집 화면
- `dashboard.html`: 센서 스트림, AI 판단(안전·양성·음성), Pico B 경보 상태, 최근 경보 기록, Pico A/B 연결 상태를 한 화면에 표시

![관제 대시보드](images/dashboard.png)

## 하드웨어

Autodesk Inventor로 하우징을 설계해 3D 프린팅함. Pico A는 발밑을 보도록 하방 30~45°로 기울였고, Pico B는 어깨끈에 붙여 진동이 몸에 바로 전달되게 함.

<p align="center">
  <img src="images/device_pico_a.png" width="35%">
  <img src="images/device_pico_b.png" width="35%">
</p>

## 트러블슈팅

- **Soft-AP 접속 실패·서버 연결 끊김**: Pico A가 Soft-AP와 Station 모드를 함께 쓰며 채널이 충돌하고, 복도 철근 콘크리트로 UDP 패킷 손실이 쌓임 → 두 모드의 채널을 분리하고, 끊기면 500ms 안에 재접속하는 예외 처리를 넣음
- **온디바이스 모델 과소적합**: 위 [모델 경량화](#pico에-올리기-위한-모델-경량화) 참고
- **캐스케이드 조건 오류**: 처음 넣은 `delta_a < 0.005` 조건이 실제 위험 데이터를 추론 전에 걸러내 삭제함
- **증강 분포 왜곡**: `delta_a`를 다시 계산하는 증강이 분포를 비틀어, `delta_a`는 독립 피처로 두고 노이즈만 더하도록 바꿈

## 한계와 향후 과제

- `husky_id=3`이 모든 라벨에 고루 나타나 오분류가 몰림 → ToF 기울기, 프레임 간 변화율 등 시계열 피처 보강 필요
- 증강 효과가 정확도 약 0.3%p로 작음 → 여러 작업자·환경의 실측 데이터 확보가 더 효과적
- 돌출/단차 구분은 이진 분류 뒤 `husky_id` 규칙으로 나눔 → 다중 분류 또는 계층형 모델로 확장 가능
- 단일 세션 데이터 → 날짜·작업자·공간을 나눈 세션 간 교차 검증 필요
- 조도 의존성, 배터리 지속 시간, 방진·방수, 장시간 착용성 검토 필요

## 자료

- [최종 보고서 (PDF)](docs/report.pdf)
