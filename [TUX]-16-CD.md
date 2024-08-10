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