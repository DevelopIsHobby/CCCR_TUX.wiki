# 우분투 환경에서 파이썬을 이용해 웹 크롤링 진행
```
# 파이썬 설치
sudo apt update
sudo apt install python3 python3-pip

# 웹 크롤링에 자주 사용되는 라이브러리 설치
pip install requests beautifulsoup4 pandas

# 웹 크롤링 스크립트 작성
cat << EOF | tee crawler.yaml
import requests
from bs4 import BeautifulSoup
import pandas as pd
import time

def fetch_data(url):
    # 웹 페이지 요청
    response = requests.get(url)
    soup = BeautifulSoup(response.text, 'html.parser')
    
    # 뉴스 출처 및 뉴스 제목 추출
    data = []
    
    for box in soup.select('.rankingnews_box'):
        # 뉴스 출처 이름 추출
        source_name_element = box.select_one('.rankingnews_box_head .rankingnews_name')
        if source_name_element:
            source_name = source_name_element.get_text(strip=True)
        else:
            continue
        
        # 뉴스 제목 추출
        news_titles = []
        for title in box.select('.rankingnews_list .list_title'):
            news_titles.append(title.get_text(strip=True))
        
        # 출처와 제목을 데이터에 추가
        for title in news_titles:
            data.append({
                'source': source_name,
                'title': title
            })
    
    return data

def save_to_csv(data, filename):
    # 데이터프레임 생성
    df = pd.DataFrame(data)
    
    # CSV 파일로 저장 (기존 파일에 데이터를 추가)
    df.to_csv(filename, mode='a', header=not pd.io.common.file_exists(filename), index=False, encoding='utf-8-sig')

def print_data(data):
    # 데이터 출력
    sources = set()  # 출처를 저장할 집합
    for idx, entry in enumerate(data, start=1):
        if entry['source'] not in sources:
            sources.add(entry['source'])
            print(f"\n뉴스 출처: {entry['source']}")
            print("뉴스 제목:")
        
        print(f"  {idx}. {entry['title']}")

def main():
    url = 'https://news.naver.com/main/ranking/popularDay.naver'  # 실제 URL로 변경
    filename = 'news_data.csv'
    
    while True:
        news_data = fetch_data(url)
        save_to_csv(news_data, filename)
        print(f"Data fetched and saved to {filename}")
        print_data(news_data)  # 데이터를 콘솔에 출력
        time.sleep(10)  # 10초 대기

if __name__ == "__main__":
    main()


EOF
```
```
python3 crawler.py
```
![image](https://github.com/user-attachments/assets/bce787fb-c396-460e-8f3c-aadbf2c6f0c5)
