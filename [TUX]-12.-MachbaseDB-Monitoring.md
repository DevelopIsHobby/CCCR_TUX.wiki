# 마크베이스 Web UI 데이터 시각화
- 참조 링크
      - 태그 테이블 : https://docs.machbase.com/kr/dbms/feature-table/tag/
      - 마크베이스 시각화 : https://www.machbase.com/post/blog-metric-monitoring
- 마크베이스는 테이블 종류가 2가지이다.
    - 로그테이블, 태그테이블
- 마크베이스 Web UI를 시각화하려면, 태그 테이블을 생성해서 데이터를 저장해야한다.

## 데이터 시각화 하는 방법
- 태그테이블 생성
```
create tag table if not exists DHTDATA (
    name VARCHAR(20) PRIMARY KEY, 
    time DATETIME BASETIME, 
    value DOUBLE SUMMARIZED
);
```
- 랜덤 데이터 전송
```
cat << EOF | tee machbase-tagtable.py
import requests
import json
from datetime import datetime  
import time
import random

def set_db_http_query(request_data, timeout_sec: int = 10):
    try:
        post_res = requests.post(f"http://{hostname}:{port}/db/query", data=f"q={request_data.replace(';', '')}", headers={'Content-Type': 'application/x-www-form-urlencoded'}, timeout=timeout_sec)
        reason = json.loads(post_res.content)['reason']
        if post_res.status_code == 200:
            return 0

        elif post_res.status_code == 500:
            if ("MACH-ERR 2233" in reason) or ("MACH-ERR 2055" in reason) or ("MACH-ERR 2026" in reason) or ("MACH-ERR 2025" in reason) or ("MACH-ERR 2024" in reason):
                print(f"DB Query Failed, Query Drop, {reason}: {request_data}")
                return 1

            print(f"DB Query Failed, {reason}: {request_data}")

    except Exception as e:
        print(f"DB Query Error: {e}")

    return 2


def get_data_insert_query(table_name: str, name: str, timestamp: str, value: any):
    return f"""insert into {table_name} values("{name}", "{timestamp}", {value});"""


if __name__ == "__main__":
    while True:
        try:
            # 랜덤 데이터를 생성합니다.
            temperature = random.uniform(10, 50)
            humidity = random.uniform(40, 70)

            if temperature is not None and humidity is not None:

                # 데이터를 보낼 machbase URL 지정합니다.
                hostname = '192.168.1.25'
                port = 31520 # WebUI 포트로 지정합니다.

                # 현재 시간을 'YYYY-MM-DD HH:MM:SS' 형식의 문자열로 가져옵니다.
                current_time = datetime.now().strftime('%Y-%m-%d %H:%M:%S')

                # 실시간 타임스탬프와 함께 쿼리를 생성합니다.
                temp_query = get_data_insert_query('DHTDATA', 'temperature', current_time, temperature)
                humidity_query = get_data_insert_query('DHTDATA', 'humidity', current_time, humidity)    

                # 생성된 쿼리를 데이터베이스로 전송합니다. 
                set_db_http_query(temp_query)
                set_db_http_query(humidity_query)

                # 5초마다 실행합니다.
                time.sleep(5)  # Sleep for 5 seconds (adjust as needed)

        except Exception as e:
            print(f"An error occurred: {e}")
            break
EOF
----



python3 machbase-tagtable.py
```
- machbase Web UI 접속 -> Tag Analyzer선택

![image](https://github.com/user-attachments/assets/967967fc-b5c2-4c69-9c42-83e350420ba1)
- 데이터 선택

![image](https://github.com/user-attachments/assets/13154a43-2e77-49e7-b8ea-5857458411d3)
![image](https://github.com/user-attachments/assets/230be2f1-f46c-45b5-92fd-013278055279)

- 위에는 [ 가이드 ] 이고, 아래는 프로젝트 진행을 위해 실제로 적용함
- 태그테이블에 다른 필드를 추가할 땐, name과 double/float값만 가져옴

- 시각화를 위해 기존 weather_data뿐만 아니라 weather_data_tag를 추가하여, 해당 테이블로 숫자값을 insert한다.

- weather.py 수정
```
import time
import requests
from bs4 import BeautifulSoup
from datetime import datetime
import pytz
import subprocess

hostname = '192.168.1.40'
port = 5654
username = 'sys'
password = 'manager'
key_file = '/home/user/.ssh/id_rsa.pub'


def get_weather_data():
    # 현재시간
    seoul_tz = pytz.timezone('Asia/Seoul')
    now_utc = datetime.now(pytz.utc)
    now_seoul = now_utc.astimezone(seoul_tz)
    time = now_seoul.strftime("%Y-%m-%d %H:%M:%S")

    # 네이버 날씨 페이지 요청
    html = requests.get('https://search.naver.com/search.naver?query=날씨')

    # BeautifulSoup 객체 생성
    soup = BeautifulSoup(html.text, 'html.parser')

    # 위치 정보
    address = soup.find('div', {'class': 'title_area _area_panel'}).find('h2', {'class': 'title'}).get_text(strip=True)

    # 현재 온도
    weather_temp_str = soup.find('div', {'class': 'temperature_text'}).get_text(strip=True).strip()[5:-1]
    temp = float(weather_temp_str)
    weather_data = soup.find('dl', {'class': 'summary_list'}).find_all('div', {'class': 'sort'})
    # 체감 온도
    feeling_temp_str = weather_data[0].get_text(strip=True).strip()[2:-1]
    feeling = float(feeling_temp_str)
    # 습도
    humidity_str = weather_data[1].get_text(strip=True).strip()[2:-1]
    humidity = float(humidity_str)

    # 날씨 상태
    status = soup.find('span', {'class': 'weather before_slash'}).get_text(strip=True)

    # 공기 상태
    weather_air = soup.find('ul', {'class': 'today_chart_list'})
    infos = weather_air.find_all('li', {'class': 'item_today'})

    # 미세먼지
    dust = infos[0].get_text(strip=True).strip()[4:]

    # 초미세먼지
    mini_dust = infos[1].get_text(strip=True).strip()[5:]

    # 자외선
    uv = infos[2].get_text(strip=True).strip()[3:]

    # 강수량
    weather_rain = soup.find('li', {'class': 'data'}).find('em', {'class': 'value'}).get_text(strip=True).strip()[:-1]

    if weather_rain == '':
        rain = 0;
    else:
        rain = float(weather_rain)

    return (time, address, temp, feeling, humidity, status, dust, mini_dust, uv, rain)

def create_weather_data(data):
    (time, address, temp, feeling, humidity, status, dust, mini_dust, uv, rain) = data
    args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=CREATE TABLE IF NOT EXISTS weather_data (time varchar(30), address varchar(30), temp float, feeling float, humidity float, status varchar(20), dust varchar(10), mini_dust varchar(10), uv varchar(10), rain float);"'

    result = subprocess.run(args, shell=True, capture_output=True, text=True, encoding='utf8')
    print("Create Command Output:")
    print(result.stdout)


def insert_weather_data(data):
    (time, address, temp, feeling, humidity, status, dust, mini_dust, uv, rain) = data
    
    args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=insert into weather_data values(\'{time}\' , \'{address}\', {temp}, {feeling}, {humidity}, \'{status}\', \'{dust}\', \'{mini_dust}\', \'{uv}\', {rain})"'

    result = subprocess.run(args, shell=True, capture_output=True, text=True, encoding='utf8')
    print("Command Output:")
    print(result.stdout)


def insert_tag_data(data):
    (time, address, temp, feeling, humidity, status, dust, mini_dust, uv, rain) = data
    current_time = datetime.now().strftime('%Y-%m-%d %H:%M:%S')

    args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=insert into weather_tag values( \'{address}\',\'{current_time}\',{temp},{feeling},{humidity},\'{status}\', \'{dust}\', \'{mini_dust}\', \'{uv}\', {rain})"'
    
    #args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=insert into weather_tag(name, value, feeling, humidity, status, dust, mini_dust, uv, rain)  values( \'{address}\', {temp}, {feeling}, {humidity}, \'{status}\', \'{dust}\', \'{mini_dust}\', \'{uv}\', {rain})"'

    result = subprocess.run(args, shell=True, capture_output=True, text=True, encoding='utf8')
    print(result.stdout)


def insert_weather_tag_data(name, value):
    current_time = datetime.now().strftime('%Y-%m-%d %H:%M:%S')

    args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=insert into weather_tag_data values( \'{name}\',\'{current_time}\',{value})"'
    result = subprocess.run(args, shell=True, capture_output=True, text=True, encoding='utf8')
    print(result.stdout)


while True:
    weather_data = get_weather_data()
    create_weather_data(weather_data)
    insert_weather_data(weather_data)
    #insert_tag_data(weather_data)
    insert_weather_tag_data('온도',weather_data[2])
    insert_weather_tag_data('체감온도',weather_data[3])
    insert_weather_tag_data('습도',weather_data[4])
    insert_weather_tag_data('강수량',weather_data[9])

    time.sleep(1)

```