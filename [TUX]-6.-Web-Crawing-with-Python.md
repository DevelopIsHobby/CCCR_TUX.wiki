# 우분투 환경에서 파이썬을 이용해 웹 크롤링 진행
```
# 파이썬 설치
sudo apt update
sudo apt install python3 python3-pip

# 웹 크롤링에 자주 사용되는 라이브러리 설치
pip install requests beautifulsoup4 pandas

# 웹 크롤링 스크립트 작성
cat << EOF | tee weather.py

from bs4 import BeautifulSoup
import requests

# 네이버 날씨 페이지 요청
html = requests.get('https://search.naver.com/search.naver?query=날씨')

# BeautifulSoup 객체 생성
soup = BeautifulSoup(html.text, 'html.parser')

# 위치 정보
address = soup.find('div', {'class': 'title_area _area_panel'}).find('h2',{'class', 'title'}).get_text(strip=True)
print("위치 : " +  address)


# 현재 온도
weather_temp = soup.find('div', {'class': 'temperature_text'}).get_text(strip=True)
print("온도 : " + weather_temp.strip()[5:])

weather_data = soup.find('dl', {'class': 'summary_list'}).find_all('div',{'class':'sort'})
# 체감 온도
feeling_temp = weather_data[0].get_text(strip=True).strip()[2:]
print("체감 온도 : " + feeling_temp)

# 습도
weather_wet = weather_data[1].get_text(strip=True).strip()[2:]
print("습도 : " + weather_wet)

# 날씨 상태
weather_status = soup.find('span', {'class': 'weather before_slash'}).get_text(strip=True)
print("날씨 상태 : " + weather_status)

# 공기 상태
weather_air = soup.find('ul', {'class': 'today_chart_list'})
infos = weather_air.find_all('li',{'class': 'item_today'})

# 미세먼지
mini_dust = infos[0].get_text(strip=True).strip()[4:]
print("미세먼지 : " + mini_dust)

# 초미세먼지
super_mini_dust = infos[1].get_text(strip=True).strip()[5:]
print("초미세먼지 : " + super_mini_dust)

# 자외선
uv = infos[2].get_text(strip=True).strip()[3:]
print("자외선 : " + uv)

# 강수량
weather_rain = soup.find('li', {'class': 'data'}).find('em', {'class','value'}).get_text(strip=True)
print("강수량 : " + weather_rain)

# 습도
#weather_wet = soup.find('div', {'class':'data_inner'}).find('span', {'class':'num'}).get_text(strip=True)
#print("습도 : " + weather_wet)

# 시간
weatherTime = soup.find('li', {'class' : '_li'}).find('dt',{'class':'time'}).get_text(strip=True)
print("시간 : " + weatherTime)



EOF
```
```
python3 weather.py
```

![image](https://github.com/user-attachments/assets/3ce6e965-db31-400e-988f-a4cca9b3f469)

```
# weather.py 수정
vim weather.py
```

```
from bs4 import BeautifulSoup
import requests
from datetime import datetime
import pytz
import subprocess

hostname = '192.168.56.41'
port = 5652
username = 'sys'
password = 'manager'
key_file = '/home/user/.ssh/id_rsa.pub'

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
address = soup.find('div', {'class': 'title_area _area_panel'}).find('h2',{'class', 'title'}).get_text(strip=True)

# 현재 온도
weather_temp = soup.find('div', {'class': 'temperature_text'}).get_text(strip=True).strip()[5:]

weather_data = soup.find('dl', {'class': 'summary_list'}).find_all('div',{'class':'sort'})
# 체감 온도
feeling_temp = weather_data[0].get_text(strip=True).strip()[2:]

# 습도
weather_wet = weather_data[1].get_text(strip=True).strip()[2:]

# 날씨 상태
weather_status = soup.find('span', {'class': 'weather before_slash'}).get_text(strip=True)

# 공기 상태
weather_air = soup.find('ul', {'class': 'today_chart_list'})
infos = weather_air.find_all('li',{'class': 'item_today'})

# 미세먼지
mini_dust = infos[0].get_text(strip=True).strip()[4:]

# 초미세먼지
super_mini_dust = infos[1].get_text(strip=True).strip()[5:]

# 자외선
uv = infos[2].get_text(strip=True).strip()[3:]

# 강수량
weather_rain = soup.find('li', {'class': 'data'}).find('em', {'class','value'}).get_text(strip=True)

# 데이터 삽입
cmd = f'sshpass -p {password} ssh -l {username} -p {port} {hostname} "insert into weather_data3 values ({address}, {weather_temp}, {feeling_temp}, {weather_wet}, {weather_status}, {mini_dust},{super_mini_dust},{uv}, {weather_rain})"'
#cmd = f'sshpass -p {password} ssh -l {username} -p {port} {hostname} "insert into weather_data3 values ( \'{address}\', \'{weather_temp}\', \'{feeling_temp}\', \'{weather_wet}\', \'{weather_status}\', \'{mini_dust}\', \'{super_mini_dust}\', \'{uv}\', \'{weather_rain}\')"'
 
print(cmd)
result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
print("Command Output:")
print(result.stdout)

```

![image](https://github.com/user-attachments/assets/605ea53e-37d5-44a2-9982-73a436210012)
- 크롤링 데이터가 Machbase에 저장되지 않음

![image](https://github.com/user-attachments/assets/e443ec39-438f-4031-93e3-172a2e73b83b)
- timestamp, double등 숫자값은 저장됨

![image](https://github.com/user-attachments/assets/6ad77dbb-0c7c-4939-b0d3-7ee82d1ea828)
- 같은 날짜 데이터도 timestamp값이 아닌 %Y-%m-%d %H:%M:%S는 저장되지 않음. fakedata.py도 모두 숫자데이터라서 저장이 되었다. Machbase DB에 직접 ssh 접속을 하거나 대시보드를 이용하면 저장이 되지만, 파이썬 모듈에서 f-string을 이용할 경우 숫자가 아닌 데이터 타입은 저장이 되지 않았다.

![image](https://github.com/user-attachments/assets/7bd47d7b-a511-4e80-be7f-a5516c5c87c2)
- VARCHAR 타입인 data('test')를 추가하자 에러가 발생하며 전송이 안된 모습

- 파이썬 웹 크롤러의 데이터를 Machbase에 실시간으로 저장하고자 했으나, 숫자를 제외한 데이터 타입의 저장이 이루어지지 않기 때문에 크롤러를 사용하지 않거나, DB종류를 변경해야할 것 같음

## 크롤링 데이터 DB저장
```
import time
import requests
from bs4 import BeautifulSoup
from datetime import datetime
import pytz
import subprocess

hostname = '192.168.56.41'
port = 5654
username = 'sys'
password = 'manager'
key_file = '/home/user/.ssh/id_rsa.pub'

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

def insert_weather_data(data):
    (time_record, address, weather_temp, feeling_temp, weather_wet, weather_status, mini_dust, super_mini_dust, uv, weather_rain) = data
    args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=insert into weather_data values(\'{time_record}\' , \'{address}\', \'{weather_temp}\', \'{feeling_temp}\', \'{weather_wet}\', \'{weather_status}\', \'{mini_dust}\', \'{super_mini_dust}\', \'{uv}\', \'{weather_rain}\')"'

    print(args)
    result = subprocess.run(args, shell=True, capture_output=True, text=True, encoding='utf8')
    print("Command Output:")
    print(result.stdout)

while True:
    weather_data = get_weather_data()
    insert_weather_data(weather_data)
    time.sleep(10)

```
```
walk --tz local 'select * from weather_data order by time desc';
```

![image](https://github.com/user-attachments/assets/c461814e-3bee-4643-bac7-78524c9a7ef0)

![image](https://github.com/user-attachments/assets/a26f41ae-a4f2-4403-baf8-e6212e369aaa)
- sshpass 명령를 curl로 변경하여 데이터를 저장할 수 있었음


## Machbase와 Spring Boot를 연동하는 방법을 찾기가 어려워서, MySQL로 데이터베이스를 변경하여 진행하기로 했으나, 방법을 찾아서 그대로 Machbase 사용

## 크롤링 데이터가 사용자의 위치기반이 아니라 서버의 위치기반이라는 것을 깨닫고 소스를 뉴스 데이터로 변경하기로 결정
```
sudo apt update
sudo apt install python3 python3-pip
pip install requests beautifulsoup4 

cat << EOF | tee world-news.py

import time
import requests
from bs4 import BeautifulSoup
from datetime import datetime
import pytz
import subprocess

hostname = '192.168.56.41'
port = 5654
username = 'sys'
password = 'manager'
key_file = '/home/user/.ssh/id_rsa.pub'

def get_news_data():
    # 네이버 날씨 페이지 요청
    html = requests.get('https://news.naver.com/section/104')

    # BeautifulSoup 객체 생성
    soup = BeautifulSoup(html.text, 'html.parser')

    # 현재시간
    seoul_tz = pytz.timezone('Asia/Seoul')
    now_utc = datetime.now(pytz.utc)
    now_seoul = now_utc.astimezone(seoul_tz)
    time_record = now_seoul.strftime("%Y-%m-%d %H:%M:%S")

    # 세계 뉴스 랭킹 1-5위
    # 제목
    world_news = soup.find_all('p', {'class': 'rl_txt'})
    first_news = world_news[0].get_text(strip=True)
    second_news = world_news[1].get_text(strip=True)
    third_news = world_news[2].get_text(strip=True)
    fourth_news = world_news[3].get_text(strip=True)
    fifth_news = world_news[4].get_text(strip=True)
    
    # 출처
    world_source = soup.find_all('a', {'class':'rl_pressimg'})
    first_source = world_source[0].get_text(strip=True)
    second_source = world_source[1].get_text(strip=True)
    third_source = world_source[2].get_text(strip=True)
    fourth_source = world_source[3].get_text(strip=True)
    fifth_source = world_source[4].get_text(strip=True)
    
    # 링크
    links = soup.find_all('a', {'class':'rl_coverlink'})
    first_link = links[0]['href']
    second_link = links[1]['href']
    third_link = links[2]['href']
    fourth_link = links[3]['href']
    fifth_link = links[4]['href']

    return (time_record, first_news, first_source, first_link, second_news, second_source, second_link,  third_news, third_source, third_link, fourth_news, fourth_source, fourth_link, fifth_news, fifth_source, fifth_link)

def insert_news_data(data):
    (ime_record, first_news, first_source, first_link, second_news, second_source, second_link,  third_news, third_source, third_link, fourth_news, fourth_source, fourth_link, fifth_news, fifth_source, fifth_link) = data
    args = f'curl -o - http://{hostname}:{port}/db/query --data-urlencode "q=insert into news_data values(\'{time_record}\' , \'{first_news}\', \'{first_source}\', \'{first_link}\', \'{second_news}\', \'{second_source}\', \'{second_link}\', \'{third_source}\', \'{third_link}\', \'{fourth_news}\', \'{fifth_source}\', \'{fifth_news}\', \'{fifth_source}\', \'{fifth_link}\')"'

    print(args)
    result = subprocess.run(args, shell=True, capture_output=True, text=True, encoding='utf8')
    print("Command Output:")
    print(result.stdout)

while True:
    news_data = get_news_data()
    insert_news_data(weather_data)
    time.sleep(10)


EOF
```
