# Control Chart Performance Plan

## 이상유형과 후보

| 이상유형 | 예 | 우선 후보 |
|---|---|---|
| 큰 Step Shift | Recipe 오류, Fixture 이동 | Shewhart |
| 작은 지속 Shift | 작은 Bias 변화 | CUSUM |
| 느린 Drift | Tool wear, Valve degradation | EWMA |
| n=1 연속 데이터 | 전수 Torque/Charge | I-MR + EWMA/CUSUM 비교 |
| Snapshot n=3~5 | 수작업 치수 | Xbar-R |
| 상대적으로 큰 n | 집합형 표본 | Xbar-S |
| 다변량 CTQ | Torque+Angle 등 | T²/MEWMA 후보 |
| Profile/Curve | Torque-Angle curve | Profile monitoring 후보 |
| 강한 자기상관 | 연속 자동 CTQ | Residual-based SPC 후보 |

## 비교지표

- ARL0: 정상상태 오경보까지 평균 관측수
- ARL1: Shift 후 신호까지 평균 관측수
- ATS: 표본간격을 반영한 평균 신호시간
- False alarms per day/shift
- Detection probability within target time
- 신호의 원인조치 가능성 및 운영부담

고정 `3σ` Shewhart의 독립 정규 가정 하 단일점 신호확률과 약 370 수준 ARL0은 기준점일 뿐, 보조규칙·추정오차·자기상관·Phase I 정제를 반영해 시뮬레이션한다.

