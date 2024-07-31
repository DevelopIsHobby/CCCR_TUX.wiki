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

생성한 노드포트에서 5654에 해당하는 포트로 접속

- 아이디: sys
- 비밀번호: manager


![image](https://github.com/user-attachments/assets/8ad3c2f5-e747-43e0-a686-29fcc0de34d1)

Shell에서 테이블 생성

![image](https://github.com/user-attachments/assets/706cde61-cf71-474d-808e-c41220aee1be)

