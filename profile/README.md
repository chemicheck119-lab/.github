# 케미체크119

소방안전 빅데이터 공모전에서 시작한 화학사고 신고 처리 PoC

물질 이름을 모르는 신고자가 목격한 내용을 토대로 후보를 찾고 출동대원이 공식 자료를 열람할 수 있도록 만든 서비스

## 신고 처리 흐름

| 단계 | 처리 내용 |
|:---|:---|
| 전화 접수 | 신고자가 말한 내용을 전사해 상황실 화면에 표시 |
| 전사 검토 | 담당자가 통화 종료 후 최종 문구를 검토하고 해당 버전으로 분석 요청 |
| 후보 검색 | 전사문에서 물질 후보를 찾고 판단 근거가 된 자료의 출처를 함께 표시 |
| 현장 확인 | 사고 물질의 CAS 등록번호를 확인한 뒤 시설 물질 번호까지 확인되면 조합 규칙 조회 |

![상황실에서 검토한 전사문으로 물질 후보를 조회하는 과정](../docs/architecture/repository.png)

## 저장소

| 저장소 | 담당 기능 |
|:---|:---|
| [front](https://github.com/chemicheck119-lab/front) | 상황실 전사 검토부터 현장 물질 확인까지 사용하는 React 대시보드 |
| [back](https://github.com/chemicheck119-lab/back) | 사건별 접근 권한 확인 후 승인된 전사 버전으로 분석을 요청하는 Spring 서버 |
| [analysis-engine](https://github.com/chemicheck119-lab/analysis-engine) | 물질 후보를 찾고 공식 자료에서 근거를 조회하는 분석 API |
| [speech-service](https://github.com/chemicheck119-lab/speech-service) | 신고 녹음을 구간별로 전사하는 음성 API |
| [data-pipeline](https://github.com/chemicheck119-lab/data-pipeline) | 데이터 출처를 기록하고 신고 단위로 평가 표본을 고정하는 도구 |
| [infra](https://github.com/chemicheck119-lab/infra) | GCP에 음성 API를 배포하고 평가 작업을 관리하는 스크립트 |

## 검증 기록

**전화 접수**

합성 신고에서 중간 전사 승인을 차단하고 담당자가 검토한 최종본으로 분석한 뒤 저장된 대응 기록을 다시 읽는 과정까지 검증

[전화 접수 검증 기록](https://github.com/chemicheck119-lab/back/blob/5a90da9ef8471ad149e0ff78bb49607363a531e8/docs/clawops-gateway-runbook.md#L117-L129)

**근거 검색**

같은 개발 장비에서 근거 문서 5858개를 대상으로 측정한 텍스트 검색 시간 중앙값이 33.582ms에서 19.881ms로 단축

[검색 시간 측정 원본](https://github.com/chemicheck119-lab/analysis-engine/blob/d239da4f369ae3e3a0e51254fef88cb29a346c13/data/evaluation/runtime_performance_snapshot_2026-07-28.json)

실제 소방 지령망을 통한 현장 검증은 미실시
