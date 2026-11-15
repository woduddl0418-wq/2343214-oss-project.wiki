
# Troubleshooting

## 1. Git Push 오류

### 발생 원인
원격 저장소와 로컬 저장소의 커밋 내용이 서로 다른 경우 발생합니다.

### 해결 방법

```bash
git pull --rebase origin main
git push origin main
```

## 2. 브랜치 충돌 오류

### 발생 원인
여러 브랜치에서 동일한 파일의 같은 부분을 수정하면 충돌이 발생할 수 있습니다.

### 해결 방법

1. 충돌이 발생한 파일을 확인합니다.
2. 파일을 열어 충돌 부분을 수정합니다.
3. 수정한 파일을 추가합니다.
4. 병합을 완료합니다.

```bash
git add .
git commit -m "fix: resolve merge conflict"
```

## 3. GitHub Actions 실행 오류

### 발생 원인
- YAML 문법 오류
- 잘못된 파일 경로
- 의존성 설치 실패
- 테스트 코드 오류

### 해결 방법

1. GitHub 저장소의 Actions 탭으로 이동합니다.
2. 실패한 Workflow를 선택합니다.
3. 오류가 발생한 Step을 확인합니다.
4. YAML 파일이나 실행 코드를 수정합니다.
5. 다시 Push하여 실행 결과를 확인합니다.

## 4. 프로젝트 실행 오류

### 발생 원인
- Python이 설치되지 않은 경우
- 필요한 라이브러리가 없는 경우
- 파일 경로가 잘못된 경우

### 해결 방법

Python 설치 여부를 확인합니다.

```bash
python --version
```

필요한 라이브러리를 설치합니다.

```bash
pip install -r requirements.txt
```

파일 경로와 실행 명령어를 다시 확인합니다.

## 5. 관련 문서

- [Getting Started](Getting-Started)
- [Development Guide](Development-Guide)
