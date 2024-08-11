
# CI/CD git action 적용시

git > settings > secret and variable 은 레포 소유자만이 접근할수있고, 보안으로 인해 한번 등록하면 아예 완전히 수정하거나 삭제는 할수있지만 기존에 작성한 내용은 볼 수 없다.
따라서 작성했던 시크릿파일에 대해서와 내용을 추후에 구성하거나 참고할 때 보면 좋을것같아 작성한다 


# GIT REPO 관련 보안설정과 상관관계

Git의 경우 모두가 볼수있게 공유되다보니 설정, 비밀번호, 계정정보등 보안에 관련한 내용이 올라와서는 안된다.
따라서 .gitignore라는 파일을 작성해, 깃에 올라가서는 안되는 파일들을 작성하게 된다
여기에는 계정정보, 접속정보는 물론 환경변수와 빌드도구, 테스트등에 대해서도 올라가지 못하게 막아놓는다

이번 프로젝트에서 작성한 git ignore 일부는 아래와 같다

```
.env
.gradle
build/
!gradle/wrapper/gradle-wrapper.jar
!**/src/main/**/build/
!**/src/test/**/build/
**/src/main/resources/*.yml
```

현재 프로젝트는 gradle로 빌드하기때문에 그래들관련한 설정과, 빌드관련 경로와 함께
.yml 로 어플리케이션 단위 설정파일, 그리고 .env 라는 환경변수를 못올라가게 설정했다.
이 환경변수는 자바의경우 @Value 어노테이션을 이용해 가져올수도 있고, 나처럼 dotenv 라는 라이브러리를 추가해 가져올수도있다.
이렇게 되면 코드 내부에서 캡슐화되기때문에 절대 정보가 노출되지않는 장점은 생기지만, 문제는 빌드시가 문제가 된다


로컬환경에서 빌드할경우, .env파일을 참고할수있기때문에 전혀문제가 되지않는다
하지만 깃에 올라간상태에서 CI/CD를 위해 git ops환경의 git action을 사용하려는 경우 
따로 워크플로우가 실행된후 참고할 .env파일이 없이 빌드가 진행되버리게 된다
이렇게 만들어진 실행파일은, 참고할 계정정보 하나 없이 소위 빈깡통 실행파일로 만들어지게 되므로 실제 구동시에 바로 에러를 뱉는다



# .env 파일 주입하기

따라서 우리는 스프링에서 의존성을 주입하듯, .env파일의 내용을 깃에서 내부적으로 빌드할때 사용할 수 있도록 파일을 넣어줘야한다. 물론 사용하는 workflow파일내부의 yaml파일도 공개파일이기때문에 깃 내부적으로 제공하는 secert변수와 암호화를 다 이용하는게 좋다

워크플로우 내 환경에 java 빌드를 위한 jdk 실행파일을 설치한 후 아래의 job을 생성하여 돌린다

```
 - name: Copy Secret variable
        env:
          ENV_SECRET: ${{ secrets.ENV_SECRET }}
          ENV_SECRET_DIR: src/main/resources
          ENV_SECRET_DIR_FILE_NAME: .env
        run:
          echo $ENV_SECRET | base64 --decode > $ENV_SECRET_DIR/$ENV_SECRET_DIR_FILE_NAME
```

해당 job실행중 사용할 환경변수로 3가지를 설정할건데
1) ENV_SECRET 
- 실제 .env 파일을 base64로 인코딩해서 직접 깃에서 제공하는 secret에 집어넣는다

2) ENV_SECRET_DIR
- 빌드시에 참고하는 경로를 적어준다. 보통 .env파일의 위치는 위와 같다

3) ENV_SECRET_DIR_FILE_NAME
- 빌드시에 참고할 파일명을 적어준다. 실제 빌드설정에 참고하는 파일명을 적어주면 되고 보통은 .env 이다



# base64 decode <-> incode

여러가지 방법이 있지만, 나는 base64 형태로 간단하게 디코딩/인코딩을 진행했다
사이트는 여러가지를 이용하면 되는데 https://www.base64decode.org/ko/ 이 사이트를 이용했다
여기서 인코딩이 암호화를 시키는거고, 디코딩이 그 인코딩된것을 다시 복호화하여 평문으로 만들어주는것이다

예를 들어 
DB_USER: admin
을 인코딩한다면 REJfVVNFUjogYWRtaW4= 요 형태로 나오게 되고 이걸 시크릿변수에 저장하면된다

그럼 실제 워크플로우 실행환경에서는
```
run:
          echo $ENV_SECRET | base64 --decode > $ENV_SECRET_DIR/$ENV_SECRET_DIR_FILE_NAME
```

이걸 이용해 다시 인코딩된 저 이상하게 생긴 문자열을 디코딩하여 제대로 빌드할수 있게되는것이다

