# Restore Note — 2026-08-16

이 작업본은 이전 ChatGPT 대화에서 `/mnt/data/SPC_Rational_Subgroup_Research_Workframe_v0.1/` 및 동명 ZIP이 존재했다는 기록을 바탕으로 복원했다.

현재 Windows 데스크톱 세션에서 확인한 결과:

- 프로젝트 `sources/`에는 파일이 없었음.
- `/mnt/data`, `C:\mnt\data`가 존재하지 않았음.
- C/F/N 드라이브에서 동명 폴더·ZIP을 찾지 못했음.

따라서 원본 ZIP을 추출하거나 기존 파일을 덮어쓰지 않았다. 향후 원본 ZIP이 연결되면 다음 병합 규칙을 적용한다.

1. ZIP을 `99_ARCHIVE/imported_original_v0.1/` 아래에 읽기전용으로 추출한다.
2. 파일명·크기·해시 목록을 생성한다.
3. 동일 파일은 보존하고, 내용이 다른 파일은 `_v0.1_original`과 `_v0.2_working`으로 병렬 보관한다.
4. 병합 결과를 Change Log와 Decision Log에 기록한다.

## 복원본 아카이브

- 파일: `SPC_Rational_Subgroup_Research_Workframe_restored_v0.2_2026-08-16.zip`
- 생성시점 항목 수: 44개(빈 폴더 항목 포함)
- SHA-256: `E283B7F50DADE657D55E470DFFD5FF4E25F021496B48399487FB2999B1EB2333`
- 이 ZIP은 과거 원본 v0.1의 대체물이 아니라 현재 대화 기반 복원 작업본이다.
