## Dockerfile commands

먼저 서버 내 컨테이너에 올릴 이미지들을 빌드한다.

### Dockerfile-cache

1. 도커 빌드를 빠르게 하기 위한 캐싱 작업이다. 빌드 후 [ghcr.io](http://ghcr.io/)에 패키지로 등록한다.
   ```shell
   docker build -f Dockerfile-cache -t lotto-gradle-cache .
   docker tag lotto-gradle-cache:latest ghcr.io/twopair/lotto-gradle-cache:latest
   docker push ghcr.io/twopair/lotto-gradle-cache:latest
   ```
2. 이후 내 Github의 Pakages 탭에 들어가서 private로 된 가시성을 public을 변경해준다.

### Dockerfile

캐싱된 작업과 함께 빠르게 빌드하고 실행한다.
```shell
docker build -f Dockerfile -t shm1193/lotto:latest --platform linux/amd64 .
docker push shm1193/lotto:latest
```

## Oracle Cloud Setting

1. 기본 파일 업데이트
   ```shell
   sudo apt update
   sudo apt upgrade
   ```
2. Java 설치 (도커에서만 할거면 안해도 됨)
   ```shell
   shell
   sudo -s # 루트 권한 설정 -> 계속 sudo 치기 귀찮으니까
   wget [oracle jdk에서 버전이랑 환경 맞는 링크 붙여넣기; 이 프로젝트는 21.0.2-x64 기준으로 진행]
   tar xvf jdk-21_linux-x64_bin.tar.gz
   mv jdk-21.0.2/ /opt/jdk-21.0.2
   ```
3. Java 설정
   ```shell
   vim ~/.bashrc
   # 아래는 ~/.bashrc 편집 내용
   # 가장 아래에 해당 소스 추가
   export JAVA_HOME=/opt/jdk-21.0.2
   export PATH=$PATH:$JAVA_HOME/bin
   # esc + :wq 로 저장하고 나오기
   source ~/.bashrc
   java --version # 정상적으로 나오는지 확인
   ```
4. Docker, Docker-compose 설치
   ```shell
   curl -fsSL https://get.docker.com/ | sudo sh
   # 현재 계정에 docker 권한 추가하기
   sudo usermod -aG docker $USER
   # 로그아웃하고 다시 로그인하면 적용됨
   sudo apt install docker-compose
   ```
5. Docker에 PostgreSQL 14.11 이미지 다운
   ```shell
   sudo docker pull postgres:14.11
   ```
6. PostgreSQL 환경을 위한 docker-compose.yml
   ```yaml
   version: "3.8"
   
   services: 
     postgres:
       image: postgres:14.11
       restart: always
       container_name: postgres
       volumes:
         - ./postgres-data:/var/lib/postgresql/data
       ports:
         - "5432:5432"
       environment:
         POSTGRES_USER: postgres
         POSTGRES_PASSWORD: postgres
         POSTGRES_DB: postgres
   ```
7. PostgreSQL 실행 및 접속 방법
   ```shell
   docker-compose up -d
   docker-compose down  # running 멈추고 싶을 때
   
   docker run -it postgres bash
   ```
8. PostgreSQL 접속후
   ```shell
   psql -U [docker-compose에 명시한 username]
   ```