
# Development Guide

## 1. 개발 환경 설정

본 프로젝트를 개발하기 위해 다음 환경을 준비해야 합니다.

- Git
- GitHub
- Python
- GitHub Actions
- Visual Studio Code

## 2. 프로젝트 폴더 구조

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

## 3. 브랜치 관리 규칙

GitHub Flow를 기반으로 브랜치를 관리합니다.

- main: 안정적인 기본 브랜치
- feature: 새로운 기능 개발
- fix: 오류 수정

새로운 작업을 시작할 때는 별도의 브랜치를 생성합니다.

```bash
git switch main
git pull origin main
git switch -c feature/작업이름
```

## 4. 커밋 메시지 규칙

Conventional Commits 규칙을 사용합니다.

- feat: 새로운 기능 추가
- fix: 오류 수정
- docs: 문서 수정
- test: 테스트 추가
- refactor: 코드 구조 개선
- chore: 기타 작업

예시:

```bash
git commit -m "feat: add dora metrics collection"
git commit -m "docs: update development guide"
```

## 5. Pull Request 작성 규칙

1. 작업 브랜치에서 코드를 수정합니다.
2. 변경 사항을 커밋합니다.
3. GitHub에서 Pull Request를 생성합니다.
4. 변경 사항과 테스트 내용을 설명합니다.
5. 리뷰어의 의견을 반영합니다.
6. 리뷰가 완료되면 main 브랜치에 병합합니다.

## 6. 코드 리뷰 규칙

- 코드의 가독성을 확인합니다.
- 오류 발생 가능성을 검토합니다.
- 불필요한 코드가 있는지 확인합니다.
- 수정이 필요한 부분은 리뷰 의견으로 남깁니다.

## 7. 관련 문서

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
