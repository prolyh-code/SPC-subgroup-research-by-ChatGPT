# TS-01 — Time Structure Screening

적용대상: 자동 전수·고빈도·시간순 CTQ 및 시계열 의존성이 의심되는 모든 데이터.

## 절차

1. 시간순 Run Sequence Plot과 Event overlay.
2. Lag plot.
3. ACF와 PACF.
4. Ljung–Box 검정은 표본크기와 다중 lag 해석을 함께 보고.
5. Trend, Cycle, Shift, Change-point 탐색.
6. Tool/Joint/Recipe 층화 전후의 자기상관 비교.
7. 독립형 관리도와 잔차기반 관리도의 명목·실제 오경보율 비교.

## 판단

- 자기상관이 원인변수 누락 또는 다중 Tool 혼합에서 생겼다면 먼저 층화·모형화를 개선한다.
- 공정 자체의 동특성이라면 예측모형 잔차 관리도, EWMA/CUSUM 또는 적절한 시간의존 한계를 검토한다.
- 자기상관을 제거했다는 이유만으로 물리적 이상 신호를 함께 제거하지 않았는지 확인한다.

## 산출물

ACF/PACF, 검정표, 시간구조 분류, 권장 관리도, 원자료와 잔차의 신호 비교.

