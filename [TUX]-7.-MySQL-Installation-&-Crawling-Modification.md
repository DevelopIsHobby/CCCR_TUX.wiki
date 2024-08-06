Machbase에서 MySQL로 변경 이유 : 1)센서 데이터를 사용하지 않고, 2)스프링부트와 연동이 힘듬 
그러나 팀원의 캐리로 Machbase DB와 스프링부트 연동이 되어 그대로 Machbase 사용하기로 결정

## MySQL 설치
```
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
