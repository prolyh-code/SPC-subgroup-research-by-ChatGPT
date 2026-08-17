# Variation Hierarchy and Variance Component Model

Torque 관측값의 초기 개념모형:

\[
Y = \mu + L + S + T + P + M + B + D + \epsilon
\]

- `L`: Line, `S`: Station, `T`: Tool/Spindle, `P`: Joint Position
- `M`: Model, `B`: Material Batch/Lot, `D`: Time Drift
- `ε`: 동일 조건의 단기 잔차

초기 분산분해는 다음을 목표로 한다.

\[
\sigma^2_{Total} = \sigma^2_{Line}+\sigma^2_{Station}+\sigma^2_{Tool}+\sigma^2_{Position}+\sigma^2_{Lot}+\sigma^2_{Time}+\sigma^2_{\epsilon}
\]

실제 설계가 nested인지 crossed인지 데이터 구조로 확인하며, 고정효과(Model/Recipe 등)와 랜덤효과(Tool/Lot 등)는 추론 목적에 맞게 결정한다. 분산성분은 단순 비율뿐 아니라 신뢰구간과 데이터 불균형 민감도를 보고한다.

## 부분군 비교안

1. 모든 Tool을 혼합한 연속 n개.
2. Tool별 n=1.
3. Tool×Joint별 n=1.
4. Tool×Joint×Recipe별 짧은 Snapshot.

각 안에서 Within σ가 어떤 성분을 포함하는지 명시하고, 원인조치 가능성과 검출대상 일치 여부를 평가한다.

