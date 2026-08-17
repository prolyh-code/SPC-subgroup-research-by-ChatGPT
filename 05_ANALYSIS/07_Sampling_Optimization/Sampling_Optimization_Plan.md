# Sampling Optimization Plan

표본설계 변수를 `(n, h)`로 두고, 자동측정은 `(n, h, r)`로 확장한다.

- `n`: 부분군 크기
- `h`: 부분군 또는 관측의 시간간격
- `r`: Raw 대비 SPC 표시·특징화 비율

후보계획을 정상, Step Shift, Slow Drift, Persistent Small Shift, Event Change 시나리오에서 반복 시뮬레이션한다. 동일 ARL이라도 `h`가 다르면 ATS가 달라지므로 실제 분/시간 단위로 비교한다.

제약조건: 측정능력, 생산속도, 표본취득시간, 파괴비용, 최소 검출확률, 최대 허용 검출지연, 데이터 보존정책.

