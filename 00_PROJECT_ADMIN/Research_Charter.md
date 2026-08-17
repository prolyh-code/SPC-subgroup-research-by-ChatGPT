# Research Charter

## 연구명

가전제품 제조공정 CTQ 데이터의 합리적 부분군 설정과 관리도·공정능력 통합 설계

## 문제정의

자동측정 CTQ는 데이터가 과다하지만 맥락이 부족하면 원인분석 가치가 낮고, 수작업·파괴시험 CTQ는 표본이 적어 통계적 신뢰도와 검출력이 부족할 수 있다. 단순한 `n=1`, `n=5` 규칙 대신 공정 물리, 변동원, 시간구조, 측정비용, 검출위험을 함께 반영하는 데이터 수집·부분군·관리도 체계가 필요하다.

## 목적

1. CTQ별 변동계층과 시간구조를 식별한다.
2. Within과 Between 변동의 운영적 정의를 수립한다.
3. 부분군 크기 `n`, 표본간격 `h`, 자동데이터 축약률 `r`의 후보를 설계한다.
4. Shewhart, I-MR, EWMA, CUSUM 및 잔차기반 관리도의 성능을 ARL/ATS로 비교한다.
5. 부분군 선택이 Within σ, Cpk, Overall σ, Ppk에 미치는 민감도를 평가한다.
6. 검사비용, 오경보비용, 미검출비용, 검출지연을 통합한 표본정책을 제안한다.
7. 가전 조립공정용 Rational Subgroup Rulebook을 작성한다.

## 범위

- 제품: 냉장고, 에어컨, 세탁기, 조리기기
- CTQ: Dimension, Gap, Angle, Refrigerant Charge, Torque, Tightening Angle/Curve, PP-band Tensile Strength 및 관련 연속형·계수형 특성
- 측정: 자동 전수, 자동 표본, 수작업, 파괴시험
- 분석: MSA, 분산성분, 시계열 구조, 부분군, 관리도, 공정능력, 비용·위험

## 제외 또는 보류

- 특정 공장의 최종 표본수 확정: 실제 공정 데이터와 손실비용이 제공될 때까지 보류
- 상용 규격 원문 재배포: 저작권 때문에 메타데이터와 적용 메모만 관리
- 공정 안정성 미확인 상태에서의 능력지수 합격 판정

## 주요 산출물

Evidence Matrix, CTQ Master, Variance Component Map, Rational Subgroup Design Matrix, ARL/ATS 비교, Cpk/Ppk 민감도 분석, Cost–Risk 최적화, Case Studies, Appliance SPC Rulebook.

