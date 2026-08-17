# Analysis Protocol

## Gate 0 — 데이터 무결성

중복, 결측, 단위, Timestamp 순서, Serial 유일성, 규격 버전, 이벤트 태그를 확인한다. Raw는 수정하지 않고 Curated 데이터에서 변환 이력을 남긴다.

## Gate 1 — 측정시스템

분해능, 안정성, Bias, 선형성, 반복성·재현성 또는 측정공정 능력을 확인한다. 측정변동이 큰 경우 공정능력 결론을 보류한다.

## Gate 2 — 구조 탐색

Run chart, 층별 분포, Box plot, Tool/Joint/Model/Lot별 요약, 결측 패턴, Event overlay를 수행한다.

## Gate 3 — 분산과 시간구조

Nested/Crossed mixed model로 분산성분을 추정하고, TS-01로 ACF·추세·주기를 점검한다.

## Gate 4 — 부분군 후보 비교

후보별 Within σ, 안정성 신호, 혼합분포, 관리한계 폭, 신호 원인을 비교한다. 제조 요구와 원인조치 가능성을 함께 평가한다.

## Gate 5 — 관리도 성능

정상상태와 Step/Drift/Persistent Shift 시나리오에서 ARL0, ARL1, ATS, False Alarm/day, Detection Probability를 비교한다.

## Gate 6 — Capability

통계적 관리상태, 분포, 독립성, 규격 유효성을 기록하고 Cpk/Ppk 및 필요 시 시간의존 모델을 산출한다. 지수에는 분석기간과 σ 추정법을 표기한다.

## Gate 7 — 경제성·운영성

측정비용, 파괴비용, 오경보 조치비용, 미검출손실, 데이터 보존비용을 포함해 계획을 선택한다.

## 재현성

각 결과에는 Data Snapshot ID, 코드 버전, 파라미터, 제외 규칙, 실행일, 검토자를 연결한다.

