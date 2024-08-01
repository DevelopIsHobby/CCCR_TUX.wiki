# MetalLB란?
- Kubernetes 사용 시 AWS, GCP, Azure와 같은 클라우드 플랫폼에서는 자체적으로 로드 밸런서(Load Balancer)를 제공해주지만, 온프레미스 클러스터에서는 로드 밸런싱 기능을 제공하는 모듈을 추가적으로 설치해야한다.
- MetalLB는 Bare-Metal-Load-Balancer의 약자로, 운영체제가 없는 Bare-Metal 환경에서 사용할 수 있는 오픈소스이다. 클라우드 환경의 로드 밸런서와 동작이 조금 다르다.
- MetalLB의 External IP 전파를 위해서 표준 프로토콜인 ARP(IPv4)/NDP(IPv6), BGP를 사용한다. 데몬셋으로 speaker 파드를 생성하여 External IP를 전파한다.

## 설치 방법
1. metallb-config.yaml 작성 
```
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 192.168.56.10-192.168.100.29
```
- MetalLB의 로드 밸런싱 정책 설정은 관련 설정 정보를 담은 configmap을 배포하여 설정할 수 있다.
- Layer2, BGP 모드가 있으며, Layer2가 더 간단하기 때문에 Layer2로 진행
    - Layer2 : 사용할 IP 주소 대역만 설정하면 사용 가능
2. metallb-system 시크릿 파일 생성
```
kubectl create secret generic -n metallb-system memberlist --from-literal=secretkey="$(openssl rand -base64 128)"
```

3. Manifest를 이용해 MetalLB 설치
```
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.11.0/manifests/namespace.yaml
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.11.0/manifests/metallb.yaml
kubectl apply -f metallb-config.yaml
```
- Manifest 구성요소는 다음과 같다.
    - metallb-system/controller
        - deployment로 배포되며, 로드 밸런싱을 수행할 external IP 주소의 할당을 처리
    - metallb-system/speaker
        - daemonset 형태로 배포되며, 외부 트래픽과 서비스를 연결해 네트워크 통신이 가능하도록 구성
4. 정상 설치 확인
```
kubectl get pod -n metallb-system
```
![image](https://github.com/user-attachments/assets/12b9e210-2138-4b73-8f15-b6aeb6101e2c)
- 정상 설치된 줄 알았으나 컨트롤러에서 계속 에러가 발생, VMware workstation pro로 변경하여 다시 진행할 예정(가상머신을 잘못 만든 것 같다)

