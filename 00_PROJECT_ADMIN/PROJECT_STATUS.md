# Project Status

기준일: 2026-08-16

| WP | 내용 | 상태 | 진행률(연구관리용) | 다음 Gate |
|---|---|---|---:|---|
| WP0 | 기존 자료·규격 검증 | 진행 중 | 60% | 유료 규격 원문 검토 및 논문 등록 확대 |
| WP1 | 제품/공정별 CTQ 분류 | 초안 완료 | 70% | 공장별 실제 CTQ Master 수신 |
| WP2 | MSA·측정시스템 | 설계 완료 | 25% | Gauge/검교정/반복측정 데이터 수신 |
| WP3 | 변동원·시간구조 | 설계 완료 | 35% | Torque 시범데이터 분산성분·ACF 분석 |
| WP4 | 부분군 후보 설계 | v1 완료 | 55% | 후보별 Phase I 비교 |
| WP5 | 관리도 성능 비교 | 계획 완료 | 20% | Monte Carlo 및 실제데이터 ARL/ATS |
| WP6 | Capability 영향 | 계획 완료 | 20% | Cpk/Ppk 민감도 계산 |
| WP7 | Sampling 경제성 | 계획 완료 | 15% | 비용·위험 파라미터 합의 |
| WP8 | 실제 공정 Pilot | 대기 | 0% | Torque 데이터 제공 |
| WP9 | 표준화 | 대기 | 5% | WP5~WP8 결과 반영 |

## 즉시 필요한 입력

1. Torque 시범데이터: Timestamp, Serial, Model, Station, Tool, Joint, Torque, Angle, Recipe, Result, Event.
2. 규격상한/하한과 목표값, 공정 변경 이력.
3. MSA 또는 반복측정 자료.
4. 검사비용, 오경보 조치비용, 미검출 손실의 범위값.

## 현재 위험

- 원본 `/mnt/data` ZIP이 현재 세션에서 접근 불가하여 과거 51개 항목과 1:1 내용 비교가 불가능하다.
- 대화 인용 중 일부 기업·컨설팅 자료는 URL/원문 확인 전이므로 Source Registry에서 `To verify`로 관리해야 한다.
- 실제 데이터가 없어 후보 표본수와 주기는 연구가설이며 운영 표준이 아니다.

