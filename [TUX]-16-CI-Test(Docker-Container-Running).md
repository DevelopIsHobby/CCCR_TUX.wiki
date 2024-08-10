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

- .jar파일에서 데이터베이스와 연결된 부분을 보자
```
@Log4j2
@Component
public class WeatherRepositoryImpl implements WeatherRepository{
    private static Connection connect()
    {
        Connection conn = null;
        try
        {
            // Dotenv dotenv = Dotenv.load();
            //String user = dotenv.get("DB_USER");
            //String password = dotenv.get("DB_PASSWORD");
            //String url = dotenv.get("DB_URL");
            //String sURL = "jdbc:machbase://"+url+"/machbasedb";

            String user = "sys";
            String password = "manager";
            String url = "192.168.1.40:5656";
            String sURL = "jdbc:machbase://"+url+"/machbasedb";

            log.info("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ url?"+url);
            System.out.println("~~~~url?"+url);

            Properties sProps = new Properties();
            sProps.put("user", user);
            sProps.put("password", password);
            log.info("user????????/"+user+password);
            Class.forName("com.machbase.jdbc.MachDriver");
            conn = DriverManager.getConnection(sURL, sProps);
        }
        catch ( ClassNotFoundException ex )
        {
            System.err.println("Exception : unable to load mariadb jdbc driver class");
        }
        catch ( Exception e )
        {
            System.err.println("Exception : " + e.getMessage());
        }
        return conn;
    }
    @Override
    public WeatherDTO getWeatherDTO() throws Exception
    //public static void main(String[] args) throws Exception
    {
        Connection conn = null;
        System.out.println("main.......dto..");
        Statement stmt = null;
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        WeatherDTO weatherDTO = null;
        try
        {
            conn = connect();
            if( conn != null )
            {
                System.out.println("machdb JDBC connected.");
                //select
                //String query = "SELECT d1, d2, d3, f1, f2, name, text, bin, to_hex(bin), v4, v6, to_char(dt,'YYYY-MM-DD HH24:MI:SS mmm:uuu:nnn') as dt from SAMPLE_TABLE";
                stmt = conn.createStatement();
                //String query = "SELECT * from weather_data";
                String query = "select time, address, temp, feeling, humidity, status, dust, mini_dust, uv, rain from weather_data limit 1";
                ResultSet rs = stmt.executeQuery(query);
                System.out.println(rs);



                while( rs.next () )
                {
                    String time = rs.getString("time");
                    String address = rs.getString("address");
                    Float temp =  rs.getFloat("temp");
                    Float feeling = rs.getFloat("feeling");
                    Float humidity = rs.getFloat("humidity");
                    String weather = rs.getString("status");
                    String dust = rs.getString("dust");
                    String mini_dust = rs.getString("mini_dust");
                    String uv = rs.getString("uv");
                    Float rain = rs.getFloat("rain");

                    weatherDTO = WeatherDTO.builder()
                            .time(time)
                            .address(address)
                            .temp(temp)
                            .feeling(feeling)
                            .humidity(humidity)
                            .weather(weather)
                            .dust(dust)
                            .mini_dust(mini_dust)
                            .uv(uv)
                            .rain(rain)
                            .build();
                }
                rs.close();
            }
        }
        catch( Exception e )
        {
            System.err.println("Exception : " + e.getMessage());
        }
        finally
        {
            if( conn != null )
            {
                conn.close();
                conn = null;
            }
        }

        return weatherDTO;
    }
}
```
- `Dotenv.load();`을 통해서 인텔리제이 내부에 있는 .env파일로부터 변수들을 가져온다.
```
// .env 파일 내용
DB_URL="192.168.1.40:5656"
DB_LONG_URL="jdbc:machbase://192.168.1.40:5656/machbasedb"
DB_USER="sys"
DB_PASSWORD="manager"
```
- 위 내용은 .gitingore에 application.yml을 설정해놓음으로써 깃허브에 저장되지 않는다.
- 그런데 워크플로우가 실행될 땐, 깃허브에 있는 소스를 빌드해서 tux_weather_test-0.0.3.jar를 생성하고, 컨테이너가 만들어질 때 /app/weather.jar을 만들게 된다. -> Dockerfile에서 경로를 build/libs/tux_weather_test-0.0.3.jar 이렇게 설정해야하는 이유인듯
- /home/user/cicd/tux_weather_test-0.0.3.jar을 그대로 복사해서 /app/weather.jar로 만드는것이 아닌 것이다.
- 이 때, 깃허브에 .env가 존재하지 않기 때문에 계속 데이터베이스와 연결이 안되어 에러가 발생한 것이다.(물론 사진에 보면 index를 안붙여서 그런 것일 수도 있다 .... 다른 버전에선 index 붙여도 안됐었음)
- 깃허브 시크릿에 .env에 관한 내용을 시크릿으로 등록하고, 워크플로우에 .env파일을 생성하도록 추가한다.

![image](https://github.com/user-attachments/assets/32b34c09-efbf-4730-a5c4-d6af46e9154d)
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
        
      - name: Copy Secret variable
        env:
          ENV_SECRET: ${{ secrets.ENV_SECRET }}
          ENV_SECRET_DIR: src/main/resources
          ENV_SECRET_DIR_FILE_NAME: .env
        run:
          echo $ENV_SECRET | base64 --decode > $ENV_SECRET_DIR/$ENV_SECRET_DIR_FILE_NAME
 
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
- 도커허브에 push된 이미지를 가져와 컨테이너를 생성한다.(20버전이다)

![image](https://github.com/user-attachments/assets/ddfd05c5-e027-499f-af06-9541c85bd9b7)
```
sudo docker container run -itd -p 8080:8080 mskim6518/argocd-k8s:weather-0.0.3-20
sudo docker container ls
```
![image](https://github.com/user-attachments/assets/296dc82e-8058-4b63-b075-609e0d28a594)
![image](https://github.com/user-attachments/assets/6b2539f4-2be0-46ad-a9a2-ec4fa4b3b25e)
- 컨테이너에서 백그라운드로 실행되고 있는데(Dockerfile에서 엔트리포인트 주석을 해제함) 웹화면이 잘 뜬 것을 확인할 수 있다.
- .env파일이 정상적으로 전달 되어서 그런듯

![image](https://github.com/user-attachments/assets/e58dd4eb-79b2-4230-947e-a6095379dbdc)
- 도커파일 엔트리포인트 주석한 상태로 직접 컨테이너에 접속해서 실행하면 위에처럼 잘 실행되는 것을 볼 수 있다.