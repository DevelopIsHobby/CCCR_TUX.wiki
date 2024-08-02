시계열 데이터베이스(Time Series Database, TSDB)는 시간에 따라 변화하는 데이터를 효율적으로 저장, 검색, 분석하도록 설계된 특수한 유형의 데이터베이스

시계열 데이터베이스는 시간에 따라 변화하는 데이터를 다루는 많은 현대적 애플리케이션에서 중요한 역할

IoT, 모니터링, 실시간 분석 분야에서 그 중요성이 계속 증가

TSDBMS로 유명한 것은 오픈소스 소프트웨어인 InfluxDB인데

프로젝트에서 사용할 것은 한국회사에서 개발한 상용 소프트웨어인 Machbase이다


### 마크베이스 파드 생성

주의! Ceph 스토리지 구성을 완료한 다음 블록 스토리지로 스토리지클래스를 생성해주어야 한다.

storageClassName: rook-ceph-block


machbase-neo.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: machbase
  labels:
    app: machbase
spec:
  ports:
  - name: sshd
    protocol: TCP
    port: 5652
    targetPort: 5652
  - name: mqtt
    protocol: TCP
    port: 5653
    targetPort: 5653
  - name: http
    protocol: TCP
    port: 5654
    targetPort: 5654
  - name: grpc
    protocol: TCP
    port: 5655
    targetPort: 5655
  - name: dbengine
    protocol: TCP
    port: 5656
    targetPort: 5656
  selector:
    app: machbase
  type: NodePort
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: machbase-pv-claim
  labels:
    app: machbase
spec:
  storageClassName: rook-ceph-block
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: machbase
  labels:
    app: machbase
    tier: machbase
spec:
  replicas: 1
  selector:
    matchLabels:
      app: machbase
  template:
    metadata:
      labels:
        app: machbase
    spec:
      containers:
        - image: machbase/machbase-neo:v8.0.20
          name: machbase
          ports:
            - name: sshd
              containerPort: 5652
            - name: mqtt
              containerPort: 5653
            - name: http
              containerPort: 5654
            - name: grpc
              containerPort: 5655
            - name: dbengine
              containerPort: 5656
          volumeMounts:
            - name: machbase-persistent-storage
              mountPath: /data
      volumes:
        - name: machbase-persistent-storage
          persistentVolumeClaim:
            claimName: machbase-pv-claim
```

kubectl get pod,pvc,pv,service

![image](https://github.com/user-attachments/assets/7159c1f8-6237-42b5-a571-98a67807870b)


### 대시보드 접속
```
kubectl get pods -o wide
```

![image](https://github.com/user-attachments/assets/96e21f10-9a03-488b-83e6-d83209ec0da2)
![image](https://github.com/user-attachments/assets/9806d8f8-ceb5-4551-8342-552dcc344906)

생성한 노드에서 5654에 해당하는 포트로 접속 (5654 포트가 대시보드와 연결되어 있기 대문에 5654포트로 접속한다)

- 아이디: sys
- 비밀번호: manager


![image](https://github.com/user-attachments/assets/8ad3c2f5-e747-43e0-a686-29fcc0de34d1)
- 남석님이 진행한 캡처 사진이기 때문에 위의 ip, 포트번호가 다름
- 위에 추가한 캡처사진대로라면 https://192.168.56.43:31739 할 경우 접속이 된다.

![image](https://github.com/user-attachments/assets/5ca341a1-8a92-47a0-8d42-9dcf9ae220a2)


### 로드밸런서 이용
```
apiVersion: v1
kind: Service
metadata:
  name: machbase
  labels:
    app: machbase
spec:
  type: LoadBalancer
  ports:
  - name: sshd
    protocol: TCP
    port: 5652
    targetPort: 5652
  - name: mqtt
    protocol: TCP
    port: 5653
    targetPort: 5653
  - name: http
    protocol: TCP
    port: 5654
    targetPort: 5654
  - name: grpc
    protocol: TCP
    port: 5655
    targetPort: 5655
  - name: dbengine
    protocol: TCP
    port: 5656
    targetPort: 5656
  selector:
    app: machbase
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: machbase-pv-claim
  labels:
    app: machbase
spec:
  storageClassName: rook-ceph-block
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: machbase
  labels:
    app: machbase
    tier: machbase
spec:
  replicas: 1
  selector:
    matchLabels:
      app: machbase
  template:
    metadata:
      labels:
        app: machbase
    spec:
      containers:
        - image: machbase/machbase-neo:v8.0.20
          name: machbase
          ports:
            - name: sshd
              containerPort: 5652
            - name: mqtt
              containerPort: 5653
            - name: http
              containerPort: 5654
            - name: grpc
              containerPort: 5655
            - name: dbengine
              containerPort: 5656
          volumeMounts:
            - name: machbase-persistent-storage
              mountPath: /data
      volumes:
        - name: machbase-persistent-storage
          persistentVolumeClaim:
            claimName: machbase-pv-claim

```
![image](https://github.com/user-attachments/assets/3fdd7f94-0410-44dd-930d-6387c192d363)

![image](https://github.com/user-attachments/assets/a688da18-735c-4668-98e2-455dfa62d333)
- SHELL 클릭

Shell에서 테이블 생성

![image](https://github.com/user-attachments/assets/706cde61-cf71-474d-808e-c41220aee1be)

# 데이터 전송하기

마스터 노드에서 실행

```
sudo apt-get install sshpass
ssh-keygen -t rsa
sudo ssh -l sys -p <5652에 대응되는 포트> <Control Node IP>  ssh-key add `cat ~/.ssh/id_rsa.pub`

# 비밀번호는 manager로 입력

# 접속 테스트

ssh -l sys -p <포트> <Control Node IP> 'show tables';
```
- 로드 밸런서의 경우,
```
sudo ssh -l sys -p 5652 192.168.56.41  ssh-key add `cat ~/.ssh/id_rsa.pub`
ssh -l sys -p 5652 192.168.56.41 'show tables';
```
![image](https://github.com/user-attachments/assets/837a3c7f-9afd-4570-bf8c-a828ad6bfddd)

### 가짜 센서 데이터 생성 후 입력하기

fakedata.py
```
import random
import time
from datetime import datetime
import subprocess


hostname = '192.168.56.11'
port = 31429
username = 'sys'
password = 'manager'
key_file = '/home/vagrant/.ssh/id_rsa.pub'


class FakeDHTSensor:
    def __init__(self, initial_temperature=25, initial_humidity=60):
        self.temperature = initial_temperature
        self.humidity = initial_humidity

    def read(self):
        # 온도와 습도를 약간씩 변동시킵니다
        self.temperature += random.uniform(-0.5, 0.5)
        self.humidity += random.uniform(-1, 1)

        # 온도와 습도가 현실적인 범위를 벗어나지 않도록 합니다
        self.temperature = max(min(self.temperature, 40), 0)
        self.humidity = max(min(self.humidity, 100), 20)

        # 가끔 읽기 실패를 시뮬레이션합니다
        if random.random() < 0.05:  # 5% 확률로 실패
            return None, None

        return round(self.humidity, 1), round(self.temperature, 1)

def main():
    sensor = FakeDHTSensor()

    while True:
        humidity, temperature = sensor.read()
        now  = datetime.now()
        formatted_now = now.timestamp()

        if humidity is not None and temperature is not None:
            cmd = f'sshpass -p {password} ssh -l {username} -p {port} {hostname} "insert into DHTDATA values({formatted_now}, {temperature}, {humidity})"'
            print(cmd)
            result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
            print("Command Output:")
            print(result.stdout)
        else:
            print('Failed to get reading. Try again!')
        
        time.sleep(2)  # 2초 대기

if __name__ == "__main__":
    main()

```

sudo python3 fakedata.py


![image](https://github.com/user-attachments/assets/b25a0161-0cb6-4cbd-b639-927a074a3e60)


마크베이스 Shell에서 확인할 수 있다

```
walk --tz local 'select * from dhtdata order by time desc';
```

![image](https://github.com/user-attachments/assets/a90a3c62-e405-41a7-a6dd-c66d74f012b7)


- 로드밸런서의 경우 fakedata.py
```
import random
import time
from datetime import datetime
import subprocess


hostname = '192.168.56.41'
port = 5652
username = 'sys'
password = 'manager'
key_file = '/home/user/.ssh/id_rsa.pub'


class FakeDHTSensor:
    def __init__(self, initial_temperature=25, initial_humidity=60):
        self.temperature = initial_temperature
        self.humidity = initial_humidity

    def read(self):
        # 온도와 습도를 약간씩 변동시킵니다
        self.temperature += random.uniform(-0.5, 0.5)
        self.humidity += random.uniform(-1, 1)

        # 온도와 습도가 현실적인 범위를 벗어나지 않도록 합니다
        self.temperature = max(min(self.temperature, 40), 0)
        self.humidity = max(min(self.humidity, 100), 20)

        # 가끔 읽기 실패를 시뮬레이션합니다
        if random.random() < 0.05:  # 5% 확률로 실패
            return None, None

        return round(self.humidity, 1), round(self.temperature, 1)

def main():
    sensor = FakeDHTSensor()

    while True:
        humidity, temperature = sensor.read()
        now  = datetime.now()
        formatted_now = now.timestamp()

        if humidity is not None and temperature is not None:
            cmd = f'sshpass -p {password} ssh -l {username} -p {port} {hostname} "insert into DHTDATA values({formatted_now}, {temperature}, {humidity})"'
            print(cmd)
            result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
            print("Command Output:")
            print(result.stdout)
        else:
            print('Failed to get reading. Try again!')
        
        time.sleep(2)  # 2초 대기

if __name__ == "__main__":
    main()
```
```
sudo python3 fakedata.py
```
![image](https://github.com/user-attachments/assets/918492f8-51bd-4255-9a2f-fc0d4392e539)
![image](https://github.com/user-attachments/assets/beb9d6b6-6539-42f1-ad70-406d4fbefde1)

