## 센서 데이터를 사용하지 않고, 스프링부트와 연동이 힘든 관계로 DB를 Machbase에서 Mysql로 변경한다.
```
vim mysql-deployment.yaml
```
```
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