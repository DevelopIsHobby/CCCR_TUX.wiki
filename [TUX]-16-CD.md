- Dockerhub에 저장한 이미지 가져오기
```
docker pull mskim6518/argocd-k8s:weather-0.0.3
```
![image](https://github.com/user-attachments/assets/06a2a3fa-7b14-4f07-93b6-efb088466828)

```
sudo docker container run -itd --name weather mskim6518/argocd-k8s:weather-0.0.3
```
![image](https://github.com/user-attachments/assets/073b3143-c08e-43a3-af1e-b28e03a558cc)
- amd64에서 빌드를 했기 때문에, 현재 서버인 arm64에서 컨테이너가 실행되지 않는다.

### workflow 수정
```
name: BuildAndPushImages

#main에 푸쉬된 경우 action.yml에 작성한 내용 수행
on:
  push:
    branches:
      - main

env:
  DOCKER_REGISTRY: docker.io
  IMAGE_REPO: mskim6518/argocd-k8s
  VERSION : 0.0.3

jobs:
  ci_cd_pipeline:
    runs-on: ubuntu-latest
    steps:
      - name: source code checkout
        # uses의 경우 Marketplace에 사전 정의된 내용을 이용하여 step 수행 
        uses: actions/checkout@v3
        
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: 'adopt'
          java-version: '17'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build with Gradle
        run: ./gradlew build
        
      - name: Log in to Docker hub
        uses: docker/login-action@v1
        with:
          registry: ${{ env.DOCKER_REGISTRY }}
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_PASSWORD }}

      - name: 서버 이미지 빌드 및 푸시
        id: build_and_push_server
         # run의 경우 직접 기재한 커맨드 수행 
        run: |
           docker build --platform linux/arm64 -f Dockerfile -t ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_REPO }}:weather-${{ env.VERSION }}-${{ github.run_number }} .
           docker push ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_REPO }}:weather-${{ env.VERSION }}-${{ github.run_number }}

```
- linux/arm64에 맞게 빌드하여 저장하도록 수정한다.
- 그리고 각 이미지에 숫자를 추가해 중복을 방지한다.

![image](https://github.com/user-attachments/assets/523906f8-13f9-490d-a62b-a3030042beeb)
```
sudo docker pull mskim6518/argocd-k8s:weather-0.0.3-7
sudo docker image ls
sudo docker container run -itd --name weather mskim6518/argocd-k8s:weather-0.0.3-7
```
![image](https://github.com/user-attachments/assets/b5c39589-3b94-4b64-bcfb-32cb86d6aa1e)
![image](https://github.com/user-attachments/assets/cff33cca-990f-43ff-851e-b9b6175172aa)
- 컨테이너가 생성되지 않는다.

```
sudo docker logs 4c80f2bde2a8644dc563f18fce501b613773acdc2b2a90e2dc32e1baeb9d43fc
```
![image](https://github.com/user-attachments/assets/eb9a9187-9073-428b-a5af-d85ea460cd90)
- 도커파일 확인해보니, workdir이 /app인데 /weather.jar을 실행하라고 해서 못찾는 것 같아 수정함
```
# 베이스 이미지 설정
FROM openjdk:17-jdk-slim

# 작업 디렉토리 설정(디렉토리가 없으면 자동 생성)
WORKDIR /app

# 현재 디렉토리의 .jar파일을 파드 안으로 복사
COPY build/libs/tux_weather_test-0.0.3.jar /app/weather.jar

# 애플리케이션 실행 명령어
ENTRYPOINT ["java", "-jar", "/app/weather.jar"]

```
![image](https://github.com/user-attachments/assets/a00bc241-b9a7-44ea-abf1-761596eaba1d)
```
docker pull mskim6518/argocd-k8s:weather-0.0.3-8
sudo docker image ls
sudo docker container run -itd mskim6518/argocd-k8s:weather-0.0.3-8
sudo docker container ls
```
![image](https://github.com/user-attachments/assets/378f3268-6fbe-46dd-9a95-47bf531e01dd)
![image](https://github.com/user-attachments/assets/c419f1c9-4261-42a6-b6b9-f11c808e3630)
- 컨테이너 안에 weather.jar 파일이 존재하는 것을 확인
- 컨테이너를 지우고, 포트를 연결해본다.
```
sudo docker container run -itd -p 8081:8080 mskim6518/argocd-k8s:weather-0.0.3-8
# 현재 컨트롤 플레인의 ip : 192.168.1.25
curl 192.168.1.25:8081
```
![image](https://github.com/user-attachments/assets/db0915bc-be4a-42b4-910b-68cb944bca70)
![image](https://github.com/user-attachments/assets/ff6a5613-9373-4e31-af2b-ad38cb429690)
- 도커이미지를 통해 스프링부트가 실행되긴했지만, 에러가 발생하였다.

```
# 베이스 이미지 설정
FROM openjdk:17-jdk-slim

# 작업 디렉토리 설정(디렉토리가 없으면 자동 생성)
WORKDIR /app

# 현재 디렉토리의 .jar파일을 파드 안으로 복사
COPY build/libs/tux_weather_test-0.0.3.jar /app/weather.jar

# 애플리케이션 실행 명령어
#ENTRYPOINT ["java", "-jar", "/app/weather.jar"]
```
- .jar파일 실행을 주석처리하고, 컨테이너로 접속하여 직접 실행시켜 보기로한다.

![image](https://github.com/user-attachments/assets/8d3fc479-0cc8-4a32-9da3-d881e984af1d)
![image](https://github.com/user-attachments/assets/d936d73c-b6a1-457d-be84-c8a57a5839cf)
- 데이터베이스에 데이터가 없어서 그런 것 같다.