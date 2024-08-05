
# Machbase Neo
마크베이스는 기본으로 클라이언트용으로 제공하는것과, 개발용으로 sdk 다운 두개를 제공한다.
해당 SDK의 경우 깃헙에도 릴리즈가 제대로 되지않아 직접 기술지원 요청해서 받았다.
sdk를 받은후 /lib나 /3rd-party 폴더를 보면 파이썬모듈을 설치할수있는 서드파티, jdbc드라이버를 구동해주는 .so 파일을 확인가능하다.

```
## machbase neo 최신버전 8.0.25. 단 yaml로 이미 받았기에 대체한다
https://docs.machbase.com/neo/releases/ 

## SDK 다운로드 - 리눅스
https://github.com/machbase/packages/releases/download/8.0.25/machbase-SDK-8.0.25.official-LINUX-X86-64-release.tgz

## SDK 다운로드 - 윈도우
https://github.com/machbase/packages/releases/download/8.0.25/machbase-SDK-8.0.25.official-WINDOWS-X86-64-release.zip
```

해당 파일을 받은후 파일을 만들어 압축을 해제한다.
편의를 위해 machbase-sdk 폴더를 만들어 이동시킨후 압축을 푼다

```
cd /home/user
mkdir machbase-sdk
mv ./machbase-SDK-8.0.25.official-LINUX-X86-64-release.tgz ./machbase-sdk
cd machbase-sdk
sudo tar -zxf machbase-SDK-8.0.25.official-LINUX-X86-64-release.tgz 
```

---

# 자바 다운받은후 환경변수 설정하기

자바설치를 위한 파일은 여러가지를 사용하지만 openjdk17 버전을 사용하기로했다.
현재 arm 아키텍쳐로 만들어진 서버에 올리므로, openjdk17-arm64로 다운받았다.
자바는 환경변수를 설정하지않으면 제대로 동작하지않기때문에... 


```
sudo apt-get update
sudo apt-get install openjdk-17-jdk
## opdn-jdk 설치가능한 리스트를 확인하고 싶다면 아래의 명령어로 확인
apt list openjdk-*
```

이후 환경변수 설정을 진행한다.
```
java --version  ##설치확인
sudo vi /etc/profile

##vi 파일 연후 수정. JAVA_HOME 만 일단 설정해줘도 ok
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64 # 본인의 Java 설치경로
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=$CLASSPATH:$JAVA_HOME/lib/ext:$JAVA_HOME/lib/tools.jar

## 시스템 재시작안하고 적용하기
source /etc/profile

## 변수 설정잘되었는지 확인하기
echo $JAVA_HOME
``` 

---

# JDBC 라이브러리 확인후 Makefile

위와같이 설정하면 이제 $MACHBASE_HOME/lib 폴더 하위에 machbase.jar가 존재하는지 확인해야한다.
아래와 같이 명령어를 구동한후 권한까지 똑같이 들어있는지 확인할것.
문서에는 권한에 대한 이야기가 없었으나 권한 설정을 해주지않으면 계속 에러를 뱉으므로 권한까지 맞춰준다.
현재 서버에는 권한이 다르게 지정되어있어서 chmod g+rw machbase.jar 로 권한을 추가로 주었다. 

```
cd $MACHBASE_HOME/lib
ls -l machbase.jar
-rw-rw-r-- 1 mach mach 78599 Jun 18 10:00 machbase.jar
```





