# Rational Subgroup Decision Framework

## 정의

합리적 부분군은 부분군 내부에는 공정의 자연적인 단기 변동을 담고, 검출하려는 특별원인·조건변화는 가능한 한 부분군 사이에 나타나도록 구성한 관측 묶음이다. `n`은 결과이며 출발점이 아니다.

## 의사결정 순서

1. CTQ의 공정 물리와 실패모드를 정의한다.
2. 측정시스템의 분해능, Bias, 반복성·재현성을 검증한다.
3. 제품·설비·Tool·Fixture·Joint·Model·Lot·시간의 데이터 계층을 그린다.
4. 각 변동원을 Within, Between, Stratification, Noise로 임시 분류한다.
5. 시간순서, 자기상관, 추세, 주기, Change-point를 점검한다.
6. 아래 Sampling Architecture 후보를 고른다.
7. 후보별 Within σ, 관리한계, 오경보, 검출지연, Cpk/Ppk 민감도를 비교한다.
8. 비용·위험과 현장 운영성을 반영해 Phase II 계획을 승인한다.

## Sampling Architecture

### RS-A — Individual Sequential

- 자동 전수·고빈도·추적가능 데이터
- `n=1`; I-MR/EWMA/CUSUM 또는 시계열 잔차 관리도
- 다중 Tool/Fixture를 혼합하기 전에 층화 가능성을 검토

### RS-B — Instantaneous Snapshot

- 수작업 또는 제한된 자동표본
- 가능한 한 짧은 시간 동안 동일한 공정상태에서 `n=3~5` 후보
- 시간에 흩어진 측정치를 사후에 한 부분군으로 묶지 않음

### RS-C — Event-Stratified Sampling

- Lot, Tool, Setup, Model, Maintenance, Supplier 변경 시 추가 표본
- 파괴시험·고비용 검사와 원인추적에 적합

### RS-D — Adaptive Sampling

- 안정 시 간격 완화, 이상징후·이벤트·Risk 증가 시 간격 강화
- 완화·강화·복귀 조건을 사전 정의하고 성능을 ATS/Cost로 검증

## 승인 체크리스트

- [ ] 부분군 내부에서 Tool/Fixture/Model/Lot가 불필요하게 혼합되지 않는다.
- [ ] 부분군 취득시간이 검출하려는 Drift/Shift 시간척도보다 충분히 짧다.
- [ ] MSA가 Within σ를 지배하지 않는다.
- [ ] 최소 20~25개의 안정 부분군 또는 데이터 적합성을 설명할 대안이 있다.
- [ ] 자기상관이 있으면 독립성 가정의 영향을 평가했다.
- [ ] Phase I 정제 규칙과 Phase II 동결 규칙을 구분했다.
- [ ] Cpk와 Ppk의 σ 추정방법·기간·층화수준을 기록했다.

