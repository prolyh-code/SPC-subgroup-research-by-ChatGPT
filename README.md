# SPC Rational Subgroup Research Workframe v0.1

가전제품 조립공정의 관리도·공정능력분석을 위한 **합리적 부분군(Rational Subgroup) 설계 연구 저장소**이다. 연구 대상은 냉장고, 에어컨, 세탁기, 조리기기 조립공정의 치수, 냉매 충전량, Bolt/Screw Torque, Tightening Angle/Curve, Gap, 각도, PP-band 인장강도 등이다.

## 핵심 연구 원칙

1. **RS-01 — Rational Subgroup First**: 부분군 크기보다 먼저 어떤 변동을 부분군 내(Within)로 보고 어떤 변동을 부분군 간(Between)에서 검출할지 정의한다.
2. **RS-02 — Joint Design of (n, h)**: 부분군 크기 `n`과 표본간격 `h`를 함께 설계한다. 자동측정에서는 데이터 축약률 `r`도 함께 검토한다.
3. 자동 전수측정은 Raw 데이터를 보존하고, SPC용 Feature 데이터만 목적에 맞게 축약한다.
4. 수작업 측정은 서로 다른 시간을 억지로 한 부분군으로 묶지 않고, 짧은 시간의 동일 조건 Snapshot을 우선 검토한다.
5. 파괴시험은 정기표본, 공정 이벤트 표본, 적응형 표본을 비용·미검출 위험과 함께 최적화한다.
6. 관리상태와 측정시스템 타당성을 확인하기 전에는 Cpk/Ppk를 단독 의사결정 근거로 사용하지 않는다.

## 폴더 안내

| 폴더 | 내용 |
|---|---|
| `00_PROJECT_ADMIN` | 연구헌장, 질문, 결정기록, 변경이력, 진행상태 |
| `01_SOURCE_LIBRARY` | 규격·논문·기관·기업 자료 등록부와 증거지도 |
| `02_PROCESS_CTQ_MAP` | 제품/공정/CTQ 분류와 부분군 설계 매트릭스 |
| `03_DATA` | Raw(read-only), Metadata, Curated, Simulated 데이터 구조 |
| `04_METHODS` | 부분군 결정, 분석 절차, 표본계획, 메타데이터 표준 |
| `05_ANALYSIS` | MSA, 분산성분, 부분군, 관리도, 능력, 시계열, 최적화 분석 |
| `06_RESULTS` | 검증된 결과와 중간 연구결론 |
| `07_REPORTS` | 경영진 요약 및 연구 진행 보고서 |
| `08_CODE` | 향후 재현 가능한 분석 코드 |
| `09_REFERENCES` | 검증된 웹 참고문헌과 인용 정보 |
| `99_ARCHIVE` | 교체 전 버전과 외부 아카이브 병합 기록 |

## 현재 상태

- 기준일: 2026-08-16
- 단계: WP0~WP4 연구 프레임 및 설계 초안 완료, WP5~WP8 분석·실증 대기
- 대표 Case Study 순서: Screw/Bolt Torque → 냉매 충전량 → 수작업 Gap → PP-band 파괴시험
- 실제 공정 데이터: 아직 미수신
- 기존 `/mnt/data` ZIP: 이전 대화에서 존재가 확인되었으나 현재 데스크톱 세션에는 마운트되지 않음. 본 폴더는 대화에서 확인된 구조와 연구 내용을 기반으로 복원한 작업본이다.

세부 진행률은 `00_PROJECT_ADMIN/PROJECT_STATUS.md`, 변경사항은 `00_PROJECT_ADMIN/CHANGELOG.md`를 참조한다.

