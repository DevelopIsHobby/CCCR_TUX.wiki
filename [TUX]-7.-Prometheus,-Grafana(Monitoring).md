프로메테우스

- 메트릭 수집: 쿠버네티스 클러스터와 애플리케이션에서 메트릭을 수집한다

- 데이터 저장: 기본적으로 http 요청을 통해 시계열 데이터로 저장한다

- 알림: 메트릭을 기반으로 경고(alert)를 만들 수 있다(alertmanager)

그라파나

- 시각화: 프로메테우스와 같은 data source에서 수집한 데이터를 대시보드 형태로 시각화

- 대시보드: 다양한 차트와 그래프로 커스터마이징 가능

- 알림: 역시 특정 조건에 따른 알림을 설정할 수 있음


수동으로 설치하는 것도 가능하지만 가급적 Helm으로 설치하는 것이 권장된다


```
# Helm 설치
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash

# 사용할 namespace 생성
kubectl create ns monitor

# 저장소 추가 후 업데이트
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

# prometheus-grafana.yaml 파일 작성

grafana:
  service:
    type: NodePort # 기본은 ClusterIP로 생성되지만 NodePort, LoadBalancer, Ingress를 사용하는게 좋다

# 프로메테우스-그라파나 설치

helm install prom prometheus-community/kube-prometheus-stack -f prometheus-grafana.yaml -n monitor
```

kubectl get all -n monitor

![image](https://github.com/user-attachments/assets/74e43482-96dc-4f37-b735-518f025da765)

svc/prom-grafana에 접속해야 한다

설정한 서비스에 따라(노드포트, 로드밸런서, 인그레스) 적절히 선택하여 접속한다

(노드포트로 접속)

![image](https://github.com/user-attachments/assets/c61d6c8a-05d0-43a4-b35c-b6ae3cb5a6fd)

- id: admin
- password: prom-operator 
(원래는 암호화되어 제공되지만 helm으로 설치한 경우 고정)

유용한 대시보드 새로 추가하기

https://grafana.com/grafana/dashboards에서 대시보드를 찾을 수 있다

dashboards - import

![image](https://github.com/user-attachments/assets/c7d998df-3774-4c19-976d-b726694186ca)

ID를 입력하면 생성이 가능하다

```
# 삭제 =
helm uninstall prom -n monitor
```