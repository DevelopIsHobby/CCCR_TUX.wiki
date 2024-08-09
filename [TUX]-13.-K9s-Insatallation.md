# k9s란?
터미널 기반 쿠버네티스 클러스터 관리도구이다.
클러스터, 파드, 네트워크 등 리소스 상태를 실시간으로 모니터링 할 수 있다.

## 설치방법
```
# k9s에서 k8s cluster의 metric을 모니터링 하기 위해 metric server 설치
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl create -f yaml
```
![image](https://github.com/user-attachments/assets/d0b6f979-c97e-4298-a537-a32340caba8c)
![image](https://github.com/user-attachments/assets/479fae60-710b-4c94-b659-6f2717e5e99a)
- components.yaml을 수정해야한다. --kubelet-insecure-tls 옵션은 인증서가 공인기관에 승인받지 않아도 무시하겠다는 의미

## k9s Install
```
cd /usr/local/bin
sudo wget https://github.com/derailed/k9s/releases/download/0.3.3/k9s_0.3.3_Linux_32-bitv7.tar.gz
sudo tar zxf k9s_0.3.3_Linux_32-bitv7.tar.gz
k9s
```
![image](https://github.com/user-attachments/assets/6b2d93c6-3ce1-4c0f-9858-9619b7e3d25c)
- :를 입력하면 커맨드 모드로 바뀐다. ns를 입력하면 네임스페이스 
- 만약 CPU, MEM에 숫자가 아닌 N/A가 뜬다면 metric-server 파드가 제대로 만들어지지 않은 것이다.