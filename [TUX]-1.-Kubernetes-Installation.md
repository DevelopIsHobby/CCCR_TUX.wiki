# 쿠버네티스 설치
## 진행 순서
1. 쿠버네티스 설치 준비
2. 컨테이너 런타임 설치
3. 쿠버네티스 설치
4. Master Node 설치
5. Worker Node 등록
6. 최종확인

## 1. 쿠버네티스 설치 준비(마스터, 워커 공통)
- Swap 메모리 비활성화
- 클러스터의 모든 시스템 간의 네트워크 연결
- 컨테이너 런타임 설치

### Swap 메모리 비활성화
```
#swap 임시 비활성화
sudo swapoff -a

#swap 영구 비활성화
sudo sed -i '/swap/s/^/#/' /etc/fstab

# 메모리 상태 확인
sudo free -m

# swap 메모리 상태확인, 출력값이 없으면 swap 메모리 비활성화 상태
sudo swapon -s
```
![image](https://github.com/user-attachments/assets/fa0e4c8f-0f51-4a03-8707-33e71828e246)

### 방화벽 및 네트워크 설정
```
# 방화벽 예외 설정(마스터, 워커)
sudo apt-get install -y firewalld
sudo systemctl start firewalld
sudo systemctl enable firewalld

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https

#마스터 노드일 경우
# API 서버
sudo firewall-cmd --permanent --add-port=6443/tcp

# ETCD
sudo firewall-cmd --permanent --add-port=2379-2380/tcp

# Kubelet
sudo firewall-cmd --permanent --add-port=10250-10252/tcp

# 쿠버네티스 네트워크 플러그인(flannel)
sudo firewall-cmd --permanent --add-port=8285/udp

# flannel의 다른 포트(네트워크 트래픽 캡슐화)
sudo firewall-cmd --permanent --add-port=8472/udp

sudo firewall-cmd --reload
```
- `sudo fireall-cmd --list-all` : 방화벽 오픈 상태 확인

![image](https://github.com/user-attachments/assets/40a770b8-2230-4d49-960c-da2770e034a1)

```
# 워커 노드일 경우

# Kubelet
sudo firewall-cmd --permanent --add-port=10250/tcp

# NodePort Service
sudo firewall-cmd --permanent --add-port=30000-32767/tcp

# flannel
sudo firewall-cmd --permanent --add-port=8285/udp

# flannel
sudo firewall-cmd --permanent --add-port=8472/udp

# Custom port
sudo firewall-cmd --permanent --add-port=26443/tcp
sudo firewall-cmd --reload
```
- `sudo fireall-cmd --list-all` : 방화벽 오픈 상태 확인

![image](https://github.com/user-attachments/assets/b78e37a1-5c82-48e2-a3be-b078605c3d70)
- 노드2, 노드3도 공통으로 설정 진행

![image](https://github.com/user-attachments/assets/7ab2b8eb-328e-4da7-9bcb-6801976c3c55)
![image](https://github.com/user-attachments/assets/8a072697-e379-4572-a9d9-fc2fdb913455)

```
# 네트워크 옵션 설정(마스터, 워커 공통 설정)
# 쿠버네티스 클러스터에서 네트워크 브릿징 기능

# /etc/modules-load.d/k8s.conf 파일 생성
sudo cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF

# /etc/sysctl.d/k8s.conf 파일 생성
sudo cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

# 시스템 재시작 없이 sysctl 파라미터 반영
sudo sysctl --system
```