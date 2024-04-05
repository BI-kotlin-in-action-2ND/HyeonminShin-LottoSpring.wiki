## 수동 배포

1. 기존 파일 제거
   1. 로컬 Docker image [lotto-gradle-cache, ghcr.io/~, shm1193/lotto] 지우기
2. 이후는 다음 순서 진행
   1. dockerfile-cache.sh 실행
   2. Github/Pakages에 lotto-gradle-cache의 가시성을 Public으로 변경
   3. dockerfile.sh 실행
3. Oracle Cloud - Lotto Spring 서버 들어가기
   1. 기존 shm1193/lotto 이미지 지우기
   2. docker-compose up -d 실행

## 자동 배포

추후 travis나 jenkins로 CI/CD를 적용할 예정