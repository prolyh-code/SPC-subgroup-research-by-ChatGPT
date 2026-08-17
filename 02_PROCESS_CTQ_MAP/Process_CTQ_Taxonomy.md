# Process–CTQ Taxonomy

## 분류축

CTQ는 제품명만으로 분류하지 않고 다음 축을 동시에 기록한다.

- 물리특성: 치수/위치, 질량/충전량, 체결, 강도, 기능, 외관
- 데이터형: 연속형, 계수형, 곡선/Profile, 이미지 Feature, 다변량
- 측정모드: 자동 전수, 자동 표본, 수작업, 파괴시험
- 공정구조: 단일/다중 Tool, Fixture, Station, Joint, Recipe, Model
- 시간구조: 독립, 자기상관, Drift, Cycle, Change-point
- 비용/위험: 측정비용, 파괴비용, 오경보비용, 미검출손실

## 변동계층

| Level | 변동 | 예 | SPC 역할 |
|---|---|---|---|
| V0 | Measurement | Gauge, Vision, Sensor, Calibration | 먼저 제거·정량화 |
| V1 | Unit-to-Unit | 연속 제품 자연변동 | Within 후보 |
| V2 | Equipment | Tool, Head, Fixture, Station | 층화 또는 Between 후보 |
| V3 | Operational | Shift, Operator, Setup | Between 후보 |
| V4 | Material/Product | Lot, Supplier, Model, Recipe | 층화/Between 후보 |
| V5 | Time | Wear, Drift, Environment, Cycle | 관리도가 검출할 대상 |

좋은 부분군은 V1을 타당하게 추정하면서 V2~V5 변화를 숨기지 않는다.

