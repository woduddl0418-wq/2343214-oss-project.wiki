Welcome to the 2343214-oss-project wiki!

# Getting Started

## 1. 프로젝트 소개

본 프로젝트는 대학생들의 과제 관리와 개발 협업을 지원하기 위한 프로젝트입니다.

주요 목표는 과제 관리 서비스인 StudyFlow의 개발 방향을 정리하고, GitHub Actions를 활용하여 DORA Metrics를 자동으로 수집하는 것입니다.

## 2. 주요 기능

### StudyFlow
- 과제 등록, 조회, 수정 및 삭제
- 과목별 과제 목록 및 마감일 관리
- 과제 진행 상태 및 완료율 확인

### DORA Metrics 자동화
- GitHub Actions를 이용한 지표 자동 수집
- DORA 4대 지표 계산
- 수집 결과를 JSON 파일로 저장

## 3. 개발 환경

- Git
- GitHub
- Python
- GitHub Actions
- HTML / CSS / JavaScript
- Java / Spring Boot
- MySQL (추후 연동 계획)

## 4. 프로젝트 폴더 구조

```text
2343214-oss-project/
├── .github/
│   └── workflows/
├── metrics/
│   ├── events.csv
│   └── dora-metrics.json
├── scripts/
│   └── collect_metrics.py
└── README.md
```

## 5. 실행 방법

1. GitHub 저장소를 Clone합니다.
2. 저장소의 파일과 폴더 구조를 확인합니다.
3. GitHub 저장소의 Actions 메뉴로 이동합니다.
4. DORA Metrics Collection 워크플로우를 실행합니다.
5. 실행 결과를 metrics/dora-metrics.json에서 확인합니다.

## 6. DORA 4대 지표

- Lead Time for Changes: 코드 변경부터 배포까지 걸리는 시간
- Deployment Frequency: 일정 기간 동안의 배포 빈도
- Mean Time to Recovery (MTTR): 장애 발생 후 복구까지 걸리는 시간
- Change Failure Rate: 배포 중 실패한 변경의 비율

## 7. 관련 문서

- [Development Guide](Development-Guide)
- [Troubleshooting](Troubleshooting)
