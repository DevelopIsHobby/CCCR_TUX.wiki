Machbase에서 MySQL로 변경 이유 : 1)센서 데이터를 사용하지 않고, 2)스프링부트와 연동이 힘듬 
그러나 팀원의 캐리로 Machbase DB와 스프링부트 연동이 되어 그대로 Machbase 사용하기로 결정

## MySQL 설치
```
sudo apt-get install mysql-server
vim mysql-deployment.yaml
```
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: rook-ceph-block
  labels:
    app: mysql
spec:
  storageClassName: rook-ceph-block
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - image: mysql:8.0
        name: mysql
        env:
        - name: MYSQL_DATABASE
          value: weather
        - name: MYSQL_USER
          value: weather
        - name: MYSQL_PASSWORD
          value: '1234'
        - name: MYSQL_ROOT_HOST
          value: '%'
        - name: MYSQL_ROOT_PASSWORD
          value: '1234'
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: rook-ceph-block
          mountPath: /var/lib/mysql
      volumes:
      - name: rook-ceph-block
        persistentVolumeClaim:
          claimName: rook-ceph-block
---
apiVersion: v1
kind: Service
metadata:
  name: mysql-lb
  labels:
    app: mysql-lb
spec:
  type: LoadBalancer
  ports:
    - port: 3306
  selector:
    app: mysql

```

**PVC를 Deployment보다 먼저 생성해야한다.**

```
kubectl get svc 
```
![image](https://github.com/user-attachments/assets/98f17ac1-2713-47cd-99bb-8d0eff18cab0)
```
mysql -u weather -p -h 192.168.56.41
```
![image](https://github.com/user-attachments/assets/164bb0b8-ba3c-4430-bf3b-8bd04b386b08)

```
show databases;
```
![image](https://github.com/user-attachments/assets/7027c459-99ec-43dc-897f-5c81d5b99354)

## 크롤링 데이터 저장
- DB에 먼저 데이터베이스, 계정 생성을 진행하고 계정에 권한을 부여해야한다.
```
mysql -u root -p
create database weather;
create user weather@localhost identified by '1234';
grant all privileges on weather.* to weather@localhost identified by '1234';
```
![image](https://github.com/user-attachments/assets/3e43726b-082d-4f14-9edc-30985d33cdcf)

```
sudo apt update
sudo apt install python3 python3-pip
pip install requests beautifulsoup4 pymysql

cat << EOF | tee weather.py

import time
import requests
from bs4 import BeautifulSoup
from datetime import datetime
import pytz
import pymysql

def get_weather_data():
    # 현재시간
    seoul_tz = pytz.timezone('Asia/Seoul')
    now_utc = datetime.now(pytz.utc)
    now_seoul = now_utc.astimezone(seoul_tz)
    time_record = now_seoul.strftime("%Y-%m-%d %H:%M:%S")

    # 네이버 날씨 페이지 요청
    html = requests.get('https://search.naver.com/search.naver?query=날씨')

    # BeautifulSoup 객체 생성
    soup = BeautifulSoup(html.text, 'html.parser')

    # 위치 정보
    address = soup.find('div', {'class': 'title_area _area_panel'}).find('h2', {'class': 'title'}).get_text(strip=True)

    # 현재 온도
    weather_temp = soup.find('div', {'class': 'temperature_text'}).get_text(strip=True).strip()[5:]

    weather_data = soup.find('dl', {'class': 'summary_list'}).find_all('div', {'class': 'sort'})
    # 체감 온도
    feeling_temp = weather_data[0].get_text(strip=True).strip()[2:]

    # 습도
    weather_wet = weather_data[1].get_text(strip=True).strip()[2:]

    # 날씨 상태
    weather_status = soup.find('span', {'class': 'weather before_slash'}).get_text(strip=True)

    # 공기 상태
    weather_air = soup.find('ul', {'class': 'today_chart_list'})
    infos = weather_air.find_all('li', {'class': 'item_today'})

    # 미세먼지
    mini_dust = infos[0].get_text(strip=True).strip()[4:]

    # 초미세먼지
    super_mini_dust = infos[1].get_text(strip=True).strip()[5:]

    # 자외선
    uv = infos[2].get_text(strip=True).strip()[3:]

    # 강수량
    weather_rain = soup.find('li', {'class': 'data'}).find('em', {'class': 'value'}).get_text(strip=True)

    return (time_record, address, weather_temp, feeling_temp, weather_wet, weather_status, mini_dust, super_mini_dust, uv, weather_rain)

def create_table_if_not_exists(connection):
    create_table_query = """
    CREATE TABLE IF NOT EXISTS weather_data (
        id INT AUTO_INCREMENT PRIMARY KEY,
        time_record DATETIME,
        address VARCHAR(100),
        weather_temp VARCHAR(10),
        feeling_temp VARCHAR(10),
        weather_wet VARCHAR(10),
        weather_status VARCHAR(50),
        mini_dust VARCHAR(10),
        super_mini_dust VARCHAR(10),
        uv VARCHAR(10),
        weather_rain VARCHAR(10)
    )
    """
    with connection.cursor() as cursor:
        cursor.execute(create_table_query)
    connection.commit()

def insert_weather_data(connection, data):
    insert_query = """
    INSERT INTO weather_data (time_record, address, weather_temp, feeling_temp, weather_wet, weather_status, mini_dust, super_mini_dust, uv, weather_rain)
    VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
    """
    with connection.cursor() as cursor:
        cursor.execute(insert_query, data)
    connection.commit()
    print(f"Data inserted successfully at {data[0]}")

def main():
    # MySQL 연결 설정
    connection = pymysql.connect(
        host='192.168.56.41',
        user='weather',       # MySQL 사용자 이름
        password='1234',   # MySQL 비밀번호
        database='weather',         # 사용할 데이터베이스 이름
        charset='utf8mb4',
        cursorclass=pymysql.cursors.DictCursor
    )

    try:
        # 테이블 생성 (없으면)
        create_table_if_not_exists(connection)
        
        # 지속적으로 날씨 데이터 가져오기 및 데이터베이스에 삽입
        while True:
            weather_data = get_weather_data()
            insert_weather_data(connection, weather_data)
            # 10초 대기
            time.sleep(5)

    finally:
        connection.close()

if __name__ == "__main__":
    main()

EOF

python3 weather.py
```
![image](https://github.com/user-attachments/assets/49531a25-a0ad-4efa-9127-3a09562cf03d)
![image](https://github.com/user-attachments/assets/f8ccb3a0-fc98-4033-a6c1-26c20d166176)

## 그라파나 연동
- Grafana Home -> Connections -> Data sources -> Add data source

![image](https://github.com/user-attachments/assets/8248f675-dd05-4f6e-9601-c505fa0f3a83)
![image](https://github.com/user-attachments/assets/704d1914-df73-454f-b20a-c4d8b645dd80)
![image](https://github.com/user-attachments/assets/202d177a-ca16-4825-b48a-740cca77f7f7)
- 대시보드 -> New dashboard -> ADD new Visulization(Edit panel)

- 날씨데이터는 변화가 없어서 fakedata.py 사용
```
pip install mysql-connector-python
vim censor_data.py
```
```
import mysql.connector
from mysql.connector import errorcode
from datetime import datetime  
import time
import random

# MySQL 연결 설정
hostname = '192.168.1.44'
port = 3306
root_user = 'root'  # MySQL 루트 사용자
root_password = '1234'  # MySQL 루트 사용자 비밀번호

# 데이터베이스와 사용자 정보
db_user = 'censor'  # 사용할 MySQL 사용자 이름
db_password = '1234'  # 사용할 MySQL 사용자 비밀번호
database = 'censor_data'  # 사용할 데이터베이스 이름

def create_database_and_user(cursor):
    try:
        cursor.execute(f"CREATE DATABASE IF NOT EXISTS {database};")
        cursor.execute(f"CREATE USER IF NOT EXISTS '{db_user}'@'%' IDENTIFIED BY '{db_password}';")
        cursor.execute(f"GRANT ALL PRIVILEGES ON {database}.* TO '{db_user}'@'%';")
        cursor.execute("FLUSH PRIVILEGES;")
        print("Database and user created or already exist.")
    except mysql.connector.Error as err:
        print(f"Failed to create database and user: {err}")

def create_table(cursor):
    create_table_query = f"""
    CREATE TABLE IF NOT EXISTS DHTDATA (
        time DATETIME,
        data_1 VARCHAR(20),
        value_1 DOUBLE,
        data_2 VARCHAR(20),
        value_2 DOUBLE,
        PRIMARY KEY (time)
    );
    """
    try:
        cursor.execute(create_table_query)
        print("Table created or already exists.")
    except mysql.connector.Error as err:
        print(f"Failed to create table: {err}")

def execute_query(query, cursor, conn):
    try:
        cursor.execute(query)
        conn.commit()
        return 0
    except mysql.connector.Error as err:
        print(f"DB Query Failed, {err}: {query}")
        return 2

def get_data_insert_query(table_name: str, timestamp: str, data_1: str, value_1: any, data_2:str, value_2: any):
    return f"""INSERT INTO {table_name} (time, data_1, value_1, data_2, value_2) VALUES ("{timestamp}", "{data_1}", {value_1}, "{data_2}", {value_2});"""

if __name__ == "__main__":
    try:
        # 루트 사용자로 연결
        conn = mysql.connector.connect(
            host=hostname,
            port=port,
            user=root_user,
            password=root_password
        )
        cursor = conn.cursor()

        # 데이터베이스와 사용자 생성
        create_database_and_user(cursor)

        # 사용자로 다시 연결
        conn.close()
        conn = mysql.connector.connect(
            host=hostname,
            port=port,
            user=db_user,
            password=db_password,
            database=database
        )
        cursor = conn.cursor()

        # 테이블 생성
        create_table(cursor)

        while True:
            try:
                # 랜덤 데이터 생성
                temperature = random.uniform(10, 50)
                humidity = random.uniform(40, 70)

                if temperature is not None and humidity is not None:
                    # 현재 시간을 'YYYY-MM-DD HH:MM:SS' 형식의 문자열로 가져오기
                    current_time = datetime.now().strftime('%Y-%m-%d %H:%M:%S')

                    # 실시간 타임스탬프와 함께 쿼리 생성
                    query = get_data_insert_query('DHTDATA', current_time, 'temperature', temperature, 'humidity', humidity)

                    # 생성된 쿼리를 데이터베이스로 전송
                    execute_query(query, cursor, conn)

                    # 1초마다 실행
                    time.sleep(1)

            except Exception as e:
                print(f"An error occurred during the loop: {e}")
                break

    except mysql.connector.Error as err:
        print(f"Error: {err}")
    finally:
        if conn.is_connected():
            cursor.close()
            conn.close()

```

![image](https://github.com/user-attachments/assets/bd99bc76-803d-4bef-8c20-6c83f8843b1a)
