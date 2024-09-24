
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
## 자바 설치확인
java --version
## 자바경로 확인하고 싶을때
find /usr/lib/jvm/ -name java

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
![image](https://github.com/user-attachments/assets/dd47dd22-8861-4c05-989e-5e494114c15f)


---


# JDBC 라이브러리 확인후 Makefile 생성

위와같이 설정하면 이제 $MACHBASE_HOME/lib 폴더 하위에 machbase.jar가 존재하는지 확인해야한다.
아래와 같이 명령어를 구동한후 권한까지 똑같이 들어있는지 확인할것.
문서에는 권한에 대한 이야기가 없었으나 권한 설정을 해주지않으면 계속 에러를 뱉으므로 권한까지 맞춰준다.
현재 서버에는 권한이 다르게 지정되어있어서 chmod g+rw machbase.jar 로 권한을 추가로 주었다. 


![image](https://github.com/user-attachments/assets/91dab1e5-29a4-455a-bf38-de132a7b146d)
- 사용자가 root로 나와 있음


```
cd $MACHBASE_HOME/lib
ls -l machbase.jar
chmod g+rw machbase.jar
-rw-rw-r-- 1 mach mach 78599 Jun 18 10:00 machbase.jar
```

문서에 따르면 $(MACHBASE_HOME)/lib/machbase.jar는 클래스 경로에 지정되어야 한다고 되어있다. 
따라서 CLASS_PATH 를 지정한 Makefile을 생성한다.
해당 makefile은 리눅스의 makefile 시스템이며, 실행이 되지않는다면 tab 으로 간격이 엄격하게 지켜졌는지 확인한다.
스페이스2번, 스페이스4번으로는 인식이 되지않으며, tab 으로만 4칸을 지정해 설정해야 파일을 읽는다.

make을 실행시, classpath와 자바의 경로를 읽어 자동으로 파일을 컴파일러해 빌드하고(컴파일러 에러시 터미널에 출력)
make run 을 실행하면 컴파일된 c파일을 읽어 자바를 실행해준다.

이때 테스트할 파일의 클래스명을 TestConnect.java 로 생성하여 테스트했고, 추후에는 이 부분을 변경하고 자동화시키면 된다.


```
CLASSPATH=".:$(MACHBASE_HOME)/lib/machbase.jar"
 
SAMPLE_SRC = TestConnect.java
 
all: build
 
build:
    -@rm -rf *.class
    javac -classpath $(CLASSPATH) -d . $(SAMPLE_SRC)
 
create_table:
    machsql -s localhost -u sys -p manager -f createTable.sql
 
select_table:
    machsql -s localhost -u sys -p manager -f selectTable.sql
 
run:
    java -classpath $(CLASSPATH) TestConnect

clean:
    rm -rf *.class

```


TestConnect.java는 간단하게 jdbc를 연결하고, 실행되는것에 중점을 두었다.
간단하게 rs 객체를 사용하여 select문까지 실행되도록 한 코드이다.

```
import java.util.*;
import java.sql.*;
import com.machbase.jdbc.*;

public class TestConnect {
    public static Connection connect()
    {
        Connection conn = null;
        try
        {
            String sURL = "jdbc:machbase://192.168.1.40:5656/weather_data";
            Properties sProps = new Properties();
            sProps.put("user", "sys");
            sProps.put("password", "manager");

            Class.forName("com.machbase.jdbc.driver");
            conn = DriverManager.getConnection(sURL, sProps);
        }
        catch ( ClassNotFoundException ex )
        {
            System.err.println("Exception : unable to load mach jdbc driver class");
        }
        catch ( Exception e )
        {
            System.err.println("Exception : " + e.getMessage());
        }
        return conn;
    }

    public static void main(String[] args) throws Exception
    {
        Connection conn = null;

        try
        {
            conn = connect();
            if( conn != null )
            {
                System.out.println("mach JDBC connected.");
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
    }
}

```
![image](https://github.com/user-attachments/assets/3747d506-8181-42c4-b400-ddb45be731d3)
- JDBC 로딩이 안된다고 나오는데, JDBC가 아예 작동을 안하면 class파일도 안만들어져야 한다.
- class파일은 만들어지는데 JDBC로딩이 안되는 상황 ... 일단 이전에 연결이 되었었고, .jar파일 실행은 정상적으로 되므로 넘어간다.


---
참고용

javac -classpath ".:/home/machbase/machbase_home/lib/machbase.jar" -d . TestConnect.java
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/user/machbase-sdk/lib
echo $LD_LIBRARY_PATH
com.machbase.jdbc.*;



--------------------------------

아래는 보완 작업 후 새로 JDBC를 했을 때 트러블 슈팅 과정이다.

SDK를 다운로드 받은 경로에서 진행한다.
/etc/profile이 아니라 ~/.bashrc를 이용했을 때의 경우
```
vim ~/.bashrc
```

```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64
export PATH=$PATH:$JAVA_HOME/bin
export CLASSPATH=$CLASSPATH:$JAVA_HOME/lib/ext:$JAVA_HOME/lib/tools.jar
export MACHBASE_HOME=/home/user/java
```

![image](https://github.com/user-attachments/assets/a42d0f33-df49-464d-84bc-a62d02678148)

```
user@kube-control:source ~/.bashrc
user@kube-control:~/java$ echo $MACHBASE_HOME
#아래처럼 MACHBASE_HOME 경로가 나와야한다.
/home/user/java
```

```
vim Makefile
```

```
CLASSPATH=".:$(MACHBASE_HOME)/lib/machbase.jar"
 
SAMPLE_SRC = TestConnect.java
 
all: build
 
build:
	-@rm -rf *.class
	javac -classpath $(CLASSPATH) -d . $(SAMPLE_SRC)
 
create_table:
	machsql -s localhost -u sys -p manager -f createTable.sql
 
select_table:
	machsql -s localhost -u sys -p manager -f selectTable.sql
 
run:
	java -classpath $(CLASSPATH) TestConnect

clean:
	rm -rf *.class

```

```
import java.util.*;
import java.sql.*;
import com.machbase.jdbc.*;

public class TestConnect {
    public static Connection connect()
    {
        Connection conn = null;
        try
        {
            String sURL = "jdbc:machbase://192.168.1.112:31122/air_condition_data";
            Properties sProps = new Properties();
            sProps.put("user", "sys");
            sProps.put("password", "manager");

            Class.forName("com.machbase.jdbc.driver");
            conn = DriverManager.getConnection(sURL, sProps);
        }
        catch ( ClassNotFoundException ex )
        {
            System.err.println("Exception : unable to load mach jdbc driver class");
        }
        catch ( Exception e )
        {
            System.err.println("Exception : " + e.getMessage());
        }
        return conn;
    }

    public static void main(String[] args) throws Exception
    {
        Connection conn = null;

        try
        {
            conn = connect();
            if( conn != null )
            {
                System.out.println("mach JDBC connected.");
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
    }
}

```

```
make
```

![image](https://github.com/user-attachments/assets/830cb738-86c4-446c-9c71-6e28cd5ddd94)

![image](https://github.com/user-attachments/assets/3e154e89-9809-4177-83f8-020e06cd2601)


```
make run
```
![image](https://github.com/user-attachments/assets/2183c684-a091-48c1-8610-bb638ebfaeed)
- 위에 했던 것처럼 여전히 JDBC 연결이 안된다고 나온다.

TestConnect.java에서 발생한 문제였다. 드라이버 이름이 "com.machbase.jdbc.MachDriver", driver가 아니고, MachDriver임

```
import java.util.*;
import java.sql.*;
import com.machbase.jdbc.*;

public class TestConnect {
    public static Connection connect() {
        Connection conn = null;
        try {
            # 포트 번호는 5656에 해당하는 포트이다. 디비 이름은 마크베이스는 모두 machbasedb로 통일
            String sURL = "jdbc:machbase://192.168.1.112:31824/machbasedb";
            Properties sProps = new Properties();
            sProps.put("user", "sys");
            sProps.put("password", "manager");

            // 드라이버 클래스 이름 수정
            Class.forName("com.machbase.jdbc.MachDriver");
            conn = DriverManager.getConnection(sURL, sProps);
        } catch (ClassNotFoundException ex) {
            System.err.println("Exception : unable to load mach jdbc driver class");
        } catch (Exception e) {
            System.err.println("Exception : " + e.getMessage());
        }
        return conn;
    }

    public static void main(String[] args) throws Exception {
        Connection conn = null;

        try {
            conn = connect();
            if (conn != null) {
                System.out.println("mach JDBC connected.");
            }
        } catch (Exception e) {
            System.err.println("Exception : " + e.getMessage());
        } finally {
            if (conn != null) {
                conn.close();
                conn = null;
            }
        }
    }
}

```

```
make run
```

![image](https://github.com/user-attachments/assets/83d8df28-324a-49bf-9fa7-0366ecb4d437)
