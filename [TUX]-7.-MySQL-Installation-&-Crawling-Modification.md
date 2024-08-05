Machbase에서 MySQL로 변경 이유 : 1)센서 데이터를 사용하지 않고, 2)스프링부트와 연동이 힘듬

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

