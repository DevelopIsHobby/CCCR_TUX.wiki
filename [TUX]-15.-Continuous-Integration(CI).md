## CI 지속적인 통합
`지속적 통합`은 개발팀이 코드를 지속적으로 통합하고, 이를 자동으로 테스트하여 통합 버그를 최소화하는 프로세스를 의미한다.
주요 특징은 다음과 같다.
- 코드 변경 사항이 발생(push)할 때마다 자동으로 빌드 및 테스트를 실행한다.
- 개발자들은 자주 코드를 통합할 수 있으며, 코드가 충돌되는 현상(conflict)를 미리 발견할 수 있다.

깃허브 액션(Github Action)뿐만 아니라 CI에는 여러 종류가 있다.
대표적으로 Jenkins, travis CI, CircleCI등이 있다. 규모가 큰 개발팀에서 주로 사용하는 도구들이다.

### 깃허브 액션
깃허브에서 제공하는 자동화 및 지속적 통합/지속적 배포(CI/CD) 서비스이다. 
기본적인 프로젝트에 대한 CI/CD 템플릿을 제공한다.
- 깃허브 -> Action -> New workflow

![image](https://github.com/user-attachments/assets/26a60ab6-55ec-4952-a561-f0a86db96872)
- 워크플로우(workflow) 작성은 yaml파일로 하며, `.github/workflows/` 디렉토리 아래에 위치해야한다.
```
  .github
  ├── workflows
  │   └── cicd-file-name.yml
  src
  app.ts
  package.json
  │
  ... 
```
- Workflow
    - 한 개 이상의 job(CI/CD)를 실행할 수 있는 일종의 프로세스를 가리킨다.
    - yaml 파일과 문법으로 구성되며 내부 스크립트에 정의된 event로 워크플로우가 실행된다.
- Event 
    - workflow가 실행되기 위한 특정한 행동을 가리킨다.
    - 예를 들어, Github에서 사용되는 `push, pull request, merge`등 코드를 관리하는 이벤트들이 해당된다.
- Jobs
    - 워크플로우에서 특정 이벤트에 따라 처리하는 프로세스를 구분하고 정의할 수 있다.
    - 프로세스는 각각의 step으로 나뉘고 이 step은 shell에서 동작하는 CLI와 동일하게 실행된다.
- Actions 
    - 반복되는 코드를 모듈이나 함수로 관리하는 것처럼 복잡하고 자주 사용되는 작업을 정의할 수 있다.
- env
    - 환경변수가 반드시 필요한 것은 아니지만, 노출되어서는 안되는 민감한 정보를 환경변수로 설정하여 사용할 수 있다.
    - `Settings -> Secrets and variable(Actions) -> New Repository secret`
![image](https://github.com/user-attachments/assets/f54dec53-1522-4b2f-8b05-2fd6353bbdd4)
```
- name: Dockerhub_username
  run: ${{ secrets.DOCKERHUB_USERNAME }}
```
## 빌드 및 테스트 자동화 구축(CI 구축)
- 스프링 프로젝트를 생성하고, 깃허브 레포지토리와 연동한다.
- .github 디렉토리를 만들고 그 안에 workflow 디렉토리를 만든 후 그 안에 yaml파일을 만들어서 원하는 workflow를 실행수 있다.

![image](https://github.com/user-attachments/assets/b440f95a-02d6-4635-abb4-31ac08cadd13)
- Actions -> new workflow -> Java with Gradle 템플릿 선택

![image](https://github.com/user-attachments/assets/5238b191-4d46-4c52-b8f6-fd213db5f949)
- .jar파일을 실행하면 웹 서비스가 시작된다. 

![image](https://github.com/user-attachments/assets/11a12d1d-6712-42ba-badb-c48fc700589f)
- Dockerfile 작성

```
vim Dockerfile
```

```
# 베이스 이미지 설정
FROM openjdk:17-jdk-slim

# 작업 디렉토리 설정
WORKDIR /app

# 현재 디렉토리의 .jar파일을 파드 안으로 복사
COPY /home/user/cicd/tux_weather_test-0.0.3.jar /app/weather.jar

# 애플리케이션 실행 명령어
ENTRYPOINT ["java", "-jar", "/app/weather.jar"]

```

- Github에 도커파일 push 해야한다. 
```
git init

# 깃허브와 동기화
git pull --rebase origin main
# 충돌이 발생할 경우 충돌을 해결한 후 계속 진행합니다.
git rebase --continue

# 도커파일 업로드
git add Dockerfile
git branch -m master main 
git commit -m "Dockerfile upload"
git push origin main
```
![image](https://github.com/user-attachments/assets/94c6bb2c-d5eb-458f-bb23-970a6a8c519b)
