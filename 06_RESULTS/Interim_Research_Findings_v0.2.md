# Interim Research Findings v0.2

기준일: 2026-08-16. 다음 내용은 문헌 기준선과 연구설계 수준의 중간결론이며, 실제 공정 데이터 검증 전 운영표준이 아니다.

## F-01 — 부분군 문제는 분산분해 문제다

부분군 크기를 먼저 정하면 Tool-to-Tool, Joint-to-Joint, Lot-to-Lot 차이를 단기 σ에 혼입할 수 있다. 우선 변동계층과 분산성분을 파악하고 Within/Between을 정해야 한다.

## F-02 — 데이터가 많아서가 아니라 맥락이 없어서 가치가 낮아진다

자동 전수 데이터는 Timestamp, Serial, Tool, Joint, Model, Recipe, Lot, Event, Measurement System이 연결되어야 원인분석이 가능하다. Raw는 보존하고 모니터링 계층만 축약하는 이중 구조가 기본안이다.

## F-03 — 수작업 표본은 Snapshot이 기본 후보다

하루 동안 흩어진 5개를 한 부분군으로 묶으면 시간·작업자·환경변동이 Within에 섞일 수 있다. 짧은 시간, 동일 조건에서 3~5개를 취하는 안을 후보로 비교한다.

## F-04 — 전수측정은 자동으로 n=1을 의미하지 않는다

시간순서, 다중 Tool/Fixture, 자기상관, Drift/Cycle을 확인한 뒤 n=1, 층화 Snapshot, 잔차기반 관리도를 비교해야 한다.

## F-05 — Sampling Plan과 Control Chart는 하나의 검출시스템이다

Shewhart, EWMA, CUSUM의 성능은 `n`, `h`, 층화, 이벤트 규칙과 결합해 평가해야 한다. ARL뿐 아니라 실제 시간단위 ATS를 사용한다.

## F-06 — 파괴시험은 비용·위험 최적화가 필수다

PP-band 등은 고정주기만으로 설계하지 않고 정기 + Lot/Setup/Event + Adaptive 표본을 비교한다. 미검출·검출지연 비용을 포함한다.

## F-07 — Capability 지수는 데이터 구조와 가정을 함께 기록해야 한다

Cpk/Ppk 차이를 단순 규칙으로 해석하지 않고 σ 추정방법, 층화, 기간, 관리상태, 시간의존성, MSA를 함께 보고한다. 관리한계와 규격한계는 분리한다.

## 다음 검증 우선순위

1. Torque 시범데이터의 Tool×Joint 분산성분과 ACF.
2. 네 가지 부분군 후보의 Within σ/Cpk 및 오경보 비교.
3. Step/Drift/Persistent Shift 시뮬레이션의 ARL/ATS.
4. 냉매 충전량, 수작업 Gap, PP-band에 동일 프레임 적용.

