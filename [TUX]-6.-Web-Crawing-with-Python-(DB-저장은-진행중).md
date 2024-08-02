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
