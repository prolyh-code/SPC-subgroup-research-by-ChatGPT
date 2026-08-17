# Minimum Metadata Standard

## 공통 필수필드

`Plant_ID`, `Line_ID`, `Station_ID`, `Equipment_ID`, `Tool_ID`, `Fixture_ID`, `Product_Serial`, `Product_Model`, `CTQ_ID`, `CTQ_Value`, `Unit`, `Timestamp`, `Cycle_No`, `Material_Lot`, `Supplier_ID`, `Recipe_ID`, `Program_ID`, `Operator_or_Shift`, `Maintenance_Event`, `Setup_Event`, `Change_Event`, `Measurement_System_ID`, `Spec_Version`.

적용되지 않는 필드는 빈값과 `Not applicable`을 구분한다. ID는 표시명과 분리하고 Master Data로 관리한다.

## Torque 추가필드

`Joint_ID`, `Final_Torque`, `Final_Angle`, `Seating_Torque`, `Seating_Angle`, `Tightening_Time`, `Curve_ID`, `Controller_Result`, `Rework_Flag`.

## 데이터 계층

1. **Raw**: 장비에서 수집한 원본; 변경 금지.
2. **Curated**: 단위·시간·Master Data·Event를 결합; 변환이력 기록.
3. **SPC Feature**: subgroup mean/range/S, residual, EWMA/CUSUM statistic 등.
4. **Report**: 승인된 KPI와 의사결정 이력.

`Measurement Frequency`와 `SPC Plot Frequency`는 별도 필드로 관리한다.

