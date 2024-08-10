## 도커허브 이미지를 쿠버네티스 deployment로 배포

![image](https://github.com/user-attachments/assets/de5e6e8b-d36a-459b-8d38-0748309c9124)
- 사용하려는 도커허브 이미지
```
vim weather .yml
```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: weather-deployment
  annotations:
    kubernetes.io/change-cause: rs1     # deployment를 롤백시켜주는 애너테이션
spec:
  replicas: 3
  selector:
    matchLabels:
      app: weather
  template:
    metadata:
      labels:
        app: weather
    spec:
      containers:
      - name: weather-server
        image: mskim6518/argocd-k8s:weather-0.0.3-20
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: weather-svc-lb
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: weather

```
![image](https://github.com/user-attachments/assets/109f8862-9d7e-416d-80e5-f4070326e262)
![image](https://github.com/user-attachments/assets/3e8a2adb-efe4-4d24-a86b-e7b44da40a30)

## ArgoCD 연동(설치는 앞에서 진행함)
- ArgoCD 대시보드 이동

![image](https://github.com/user-attachments/assets/a41042ec-81b3-4da9-a645-36b7e1f8559e)
- applications -> new app

![image](https://github.com/user-attachments/assets/0b85a5cb-792d-4e4a-bdd7-809225ce5ddf)
- 옵션 설명
    - SET DELETION FINALIZER : 애플리케이션을 삭제할 때 해당 애플리케이션과 관련된 쿠버네티스 리소스의 finalizer 목록을 통해 삭제에 대한 의존성을 부여한다.
    - SKIP SCHEMA VALIDATION : 애플리케이션 매니페스트에 대한 yaml 스키마의 유효성 검사를 건너뛴다.
    - AUTO-CREATE NAMESPACE : 클러스터에 네임스페이스가 없는 경우 애플리케이션에 대한 네임스페이스를 자동으로 생성한다.
    - PRUNE-LAST : 동기화 작업의 마지막 단게에서 현재 배포된 버전에 없는 리소스를 제거한다.
    - APPLY OUT OF SYNC ONLY : yaml파일과 현재 클러스터 상태를 비교하여, 상태가 동기화되지 않은 리소스에 대해서만 업데이트
    - RESPECT IGNORE DIFFERENCES : 배포된 애플리케이션 상태와 원하는 애플리케이션 상태(git)간의 특정 필드의 차이점을 무시하여 변경할 수 있다.
    - SERVER-SIDE APPLY : 서버 측 적용 api를 사용하여 애플리케이션 매니패스트를 적용한다. 서버측 적용 api는 쿠버네티스 api 서버에서 제공하는 api이다.

![image](https://github.com/user-attachments/assets/164f4d24-8c7c-44c6-a54f-9994588853f5)
- path에 '.'을 찍는다.

![image](https://github.com/user-attachments/assets/c9e3f8fd-63f2-4e4d-9cf6-9128f5a9bf51)
- 위에 있는 create 클릭

![image](https://github.com/user-attachments/assets/fc59bf38-16d2-497f-a5ab-e073e13b5b2a)
![image](https://github.com/user-attachments/assets/9deb350b-57f0-48c6-882d-8f1ca3defe00)
- 잘 생성 되었다. 이제 깃허브에 변동이 발생하면, 이를 감지하여 자동으로 배포한다.

## Git 저장소 변경
- 기존에 weather.yml에 의해 생성된 deployment, svc를 삭제한다.

![image](https://github.com/user-attachments/assets/e6ee8d8a-d9fd-49bc-8e4d-d07d1b8106b1)
- weather.yml을 깃허브에 추가해본다.

![image](https://github.com/user-attachments/assets/4752c3b3-fb95-4bcf-9609-956bf7a0b4d1)
- 깃허브 확인

![image](https://github.com/user-attachments/assets/aae197a8-fb92-4fab-92d3-403893f82dd0)
- ArgoCD 확인

![image](https://github.com/user-attachments/assets/18fdabd1-8929-4f1e-b9b1-e4fe67e22564)
- 생성된 파드, 서비스, 웹 화면 확인

![image](https://github.com/user-attachments/assets/e35df22c-f29f-43d6-bfe9-8353e1f285c4)
![image](https://github.com/user-attachments/assets/2a8feba9-2fc7-4a96-9fed-86624e41f238)
- 깃허브의 변화를 감지해서, ArgoCD가 자동으로 deployment를 생성해 웹 서비스를 배포하였다.

- 과정을 정리하면
    - Push -> Github Action Workflow -> JAR build -> Docker Image Build -> Doker Image push -> deployment.yml change -> argoCD -> Kubernetes cluster change

```
vim weather.yml
```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: weather-deployment
  annotations:
    kubernetes.io/change-cause: rs1     # deployment를 롤백시켜주는 애너테이션
spec:
  replicas: 3
  selector:
    matchLabels:
      app: weather
  template:
    metadata:
      labels:
        app: weather
    spec:
      containers:
      - name: weather-server
        image: mskim6518/argocd-k8s
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: weather-svc-lb
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: weather
```
- 이렇게 할 경우, weather.yml이 깃허브에 업로드 될 때마다 가장 최신 버전의 이미지를 가져와 배포한다.