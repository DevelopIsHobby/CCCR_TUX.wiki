# 쿠버네티스 설치
## 진행 순서
1. 쿠버네티스 설치 준비
2. 컨테이너 런타임 설치
3. 쿠버네티스 설치
4. Master Node 구성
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
# 방화벽 예외 설정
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
# 네트워크 옵션 설정
# 쿠버네티스 클러스터에서 네트워크 브릿징 기능

# /etc/modules-load.d/k8s.conf 파일 생성
# 쿠버네티스는 iptables를 이용해 파드간 통신을 가능하게 한다. 따라서 아래와 같이 설정해야한다.
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# /etc/sysctl.d/k8s.conf 파일 생성\
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF


# 시스템 재시작 없이 sysctl 파라미터 반영
sudo sysctl --system
```

## 2. 컨테이너 런타임 설치(CRI)
> 쿠버네티스는 컨테이너들을 통합 관리하는 오케스트레이션 플랫폼이기 때문에 실행, 관리 등의 역활을 수행하는 컨테이너 런타임을 별도 설치해야 한다.
>
> 쿠버네티스 설치에 앞서 도커를 선행 설치하는 이유는, 도커의 핵심 컨테이너 런타임 기능을 독립 실행형 구성요소로 확장한 것이 Containerd이기 때문에 도커의 컨테이너 런타임인 Containerd를 쿠버네티스의 컨테이너 런타임으로 사용 가능하기 때문이다.
![image](https://github.com/user-attachments/assets/4707d072-b887-492f-a06f-b8d41227b04c)
(출처 : https://jbground.tistory.com/107)

### 도커 설치 후 Containerd 패키지 사용
```
# apt 업데이트
sudo apt-get update

# 필수 패키지 설치
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

#공개키 다운로드
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 저장소 등록
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 저장소 추가로 apt 업데이트
sudo apt update

# 도커 설치
sudo apt install -y docker.io

# 도커 버전 조회
docker --version

# /etc/docker 디렉토리 생성
sudo mkdir /etc/docker

# damon.json 파일 추가
sudo cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF

# 도커 재시작
sudo service docker restart

# 도커 상태 조회
sudo service docker status

```
![image](https://github.com/user-attachments/assets/72335e2f-583e-4d29-89e2-9b95173e049d)
![image](https://github.com/user-attachments/assets/20a67195-cf3a-414b-806d-b0ff57f79da5)
![image](https://github.com/user-attachments/assets/e20c97e6-c3a1-4f9e-8bcd-0a20de49005c)
![image](https://github.com/user-attachments/assets/6ddf32dc-09e0-4c4f-8a00-3bfa1430920b)

## 3. 쿠버네티스 클러스터(Kubernetes Clutser) 설치
```
# apt 저장소 업데이트
sudo apt-get update

# keyrings 디렉토리 생성
sudo mkdir -p /etc/apt/keyrings

# 구글 클라우드의 공개 사이닝 키를 다운로드 한다.
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-archive-keyring.gpg

# apt 저장소에 쿠버네티스 저장소 추가
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# apt 저장소를 업데이트하고, kubelet, kubeadm, kubectl을 설치하고 해당 버전을 고정한다.
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

#쿠버네티스 설치 버전 조회
kubelet --version
kubeadm version
kubectl version

#kubelet service 확인
sudo systemctl status kubelet.service
```
![image](https://github.com/user-attachments/assets/cab21d4f-ab05-4e71-ae67-96488a5887b3)
![image](https://github.com/user-attachments/assets/937e3a1e-dd86-40ce-a14e-ff698924a7eb)
![image](https://github.com/user-attachments/assets/7256f723-f53b-4211-9249-d4cd695ed6d3)
![image](https://github.com/user-attachments/assets/4a15c918-6709-4858-925b-c4bb87134c67)

# Master Node 구성
> kubeadm을 통해 Control-Plane 설정을 완료하면 Worker Node의 Join키가 발급되고 해당 키로 Worker Node를 등록할 수 있다.
>
> Calico, Flannel 중 하나만 사용
```
# 쿠버네티스 클러스터를 초기화하여 새로운 마스터 노드를 생성하는 명령어
# 별도의 옵션을 설정하지 않으면 디폴트 값으로 적용
kubeadm init [ 옵션 ]

# Flannel(디폴트) : 기본 네트워크 플러그인으로 간단한 네트워크 서비스 제공
sudo kubeadm init

# Calico : 쿠버네티스 클러스터의 정책과 라우팅을 지원, 네트워크 CIDR 범위를 지정해야 한다.
# pod-network-cidr : 클러스터에 대한 Pod 네트워크 CIDR 범위 지정(범위 변경하면 에러발생)
sudo kubeadm init \
  --control-plane-endpoint 192.168.56.11 \
  --apiserver-advertise-address 192.168.56.11 \
  --pod-network-cidr 192.168.0.0/16

# 위 명령어 실행 결과로 토큰, 해시키 발급
# kubeadm join 192.168.56.11:6443 --token sbdvpt.qopkwrl32zmpy2xu \
	--discovery-token-ca-cert-hash sha256:e82495bde441e2f54d5f89f77e3b46d3aa0a8fa6fa96de2c8bcd3a5ec1c60f9c



# root 계정이 아닌 다른 계정에서도 kubectl을 사용하기 위한 설정
sudo mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# CNI(Container Network Interface) : 컨테이너 간의 네트워크를 제어할 수 있는 플러그인
# 컨테이너 런타임에서 네트워크 사용을 가능하게 하는 플러그인이다.
# 쿠버네티스에서 사용되는 파드들은 기본적으로 오버레이 네트워크 방식을 적용하여 엔드포인트 간의 네트워크 구조를 추상화해 네트워크 통신 경로를 단순화한다. 이 때 사용하는 플러그인은 설정 방법마다 다르다.
# Calico 사용을 추천

# Flannel
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

# Calico
curl  https://calico-v3-25.netlify.app/archive/v3.25/manifests/calico.yaml -O --insecure 
kubectl apply -f calico.yaml

# CNI 플러그인 상태 확인
kubectl get pods -A -o wide

```
![image](https://github.com/user-attachments/assets/2f41dee3-69fa-49c9-aaf8-2f061ce2be6c)
- kubeadm init이 완료되고 난 다음에는 kubelet이 정상적으로 실행되고 있는지 확인해야 한다.

![image](https://github.com/user-attachments/assets/c848d95b-5f7b-449e-bbb1-1b4767c7f15c)
- 이후 시간이 조금 지나면 아래와 같이 네트워크 연결이 중단되었다는 에러가 발생한다.

![image](https://github.com/user-attachments/assets/4a21bb75-0995-46b4-8137-a3256ede2076)
- 가상머신을 처음부터 다시 생성하면서, NAT IP 주소가 10.0.2.15로 모두 동일했음을 발견하였다.
- 수동으로 NAT IP 주소를 변경한 다음 다시 진행하면서, 정상적으로 쿠버네티스 클러스터를 구축할 수 있었다.

![image](https://github.com/user-attachments/assets/2aca51d4-58f4-4d78-9acc-5ef0f64c7eaa)
- 그런데 또 시간이 지난후 이렇게 바뀜
- **위의 방법이 올바른 해결방법이 아니었음 -> NAT IP 주소 바꾸지 말 것**
- 노드 별로 10.0.2.15가 정상(Vagrant와 비교해보니)

![image](https://github.com/user-attachments/assets/3b46b8d9-2d3a-4ad2-b270-e3cf702a3ce8)

- 이처럼 6443 refused, apiserver, proxy, crashbackoff(모두 발생했었음) 오류가 발생했을 경우 containerd 설정 문제일 가능성이 있다.
- **containerd와 docker가 동일한 포트를 사용하면서 충돌이 일어나는 것이 원인이었음**

![image](https://github.com/user-attachments/assets/b8a08aa9-49d9-49f8-a8bf-63c495170800)
- 아래와 같은 설정을 통해 containerd를 컨테이너 런타임으로 사용하게 설정한다. 또한 containerd가 systemd를 사용하여 cgroups를 관리하도록 한다.
- cgroup은 컴퓨터의 리소스를 관리하는 기능임
- containerd는 cgroup을 이용해 리소스를 관리함
```
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl restart kubelet
```
![image](https://github.com/user-attachments/assets/812477a8-8311-402e-89e9-0e7667e4de6a)
![image](https://github.com/user-attachments/assets/44315145-592c-4a8d-baa2-91e06e97eba2)
![image](https://github.com/user-attachments/assets/ca6efa97-bb39-418a-9dcb-d81e0f6c5a91)
- 앞서 보았던 네트워크 연결 문제가 해결됨(워커노드에서는 kubectl 명령어를 사용할 수 없다.)

![image](https://github.com/user-attachments/assets/ba3ff20e-0ac6-4129-9d74-f74e51e5e5a2)
- 파드도 정상적으로 실행이 되는데, 접속이 되지 않는다.

![image](https://github.com/user-attachments/assets/19116f83-e01e-4a4e-a502-268863d7bbb1)
- 노드로 핑을 보냈을 때, 핑이 가지 않음을 확인함

![image](https://github.com/user-attachments/assets/ee72d490-ef98-47e8-8933-40caf76254e0)
- 노드의의 주소가 192.168.56.0/24이 아닌, 잘못 설정된 NAT IP 주소로 등록되어 있는 것이 원인(NAT IP를 건들지 않아도, 10.0.2.15로 동일하기 때문에 192.168.56.0/24로 변경을 해야함)
- 마스터노드, 워커노드에서 모두 진행해야한다.
- `sudo vim /usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf`

![image](https://github.com/user-attachments/assets/e3b272fd-bdd8-40e3-ab40-2203ff61d3a0)
- EnvironmentFile에 정의되어 있는 파일을 통해 ip 주소를 변경한다.
- `sudo vim /etc/default/kubelet`

![image](https://github.com/user-attachments/assets/95c94422-cf48-4c3a-92f4-52bc517a13b3)
```
KUBELET_EXTRA_ARGS=--node-ip=192.168.56.11

sudo systemctl daemon-reload
sudo systemctl restart kubelet
```
- 이 과정을 워커노드에서도 진행한다.

![image](https://github.com/user-attachments/assets/b51506f0-a876-4180-8a75-ca3002c7f219)
- `kubectl exec -it myapp-pod /bin/sh` : /bin/bash는 없다고 해서 /sh이용

![image](https://github.com/user-attachments/assets/9c4c08a1-8af2-4369-b7a5-62c34654b06a)
- 정상적으로 파드 접속이 이루어졌다!

![image](https://github.com/user-attachments/assets/0b8f49f4-34dc-4379-b442-8c648c5f5337)
- 그러나 calico-node 0/1은 변하지 않는 상태
- `kubectl describe pods [pod name]'

![image](https://github.com/user-attachments/assets/b662a932-0fc5-420b-bc84-21a11b500260)
- BIRD is not ready: BGP not ~ 오류는 calico-node가 nic 인터페이스가 2개일 때 어떤 인터페이스를 찾아야할지 몰라서 발생하는 에러이다.
- `kubectl set env daemonset/calico-node -n kube-system IP_AUTODETECTION_METHOD=interface=enp0s8` : calico-node가 enp0s8 NIC으로 설정되게함
- 그래도 안됨
- kube-control에 있는 calico-node만 살아있는 것을 발견
- 각 노드에 아래 과정 진행
```
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

![image](https://github.com/user-attachments/assets/97c658dd-a155-44e3-8d5b-cc6c6a644b07)
- Containerd와 docker 충돌이 원인이었음..
- 모든 파드 활성화 완료


## Worker Node 등록
### 마스터 노드에서 kubeadm init을 통해 생성한 join 명령어를 이용하여 워커 노드 등록
```
sudo kubeadm join 192.168.56.21:6443 --token ufihxz.wdmlmck94uy22f7e --discovery-token-ca-cert-hash sha256:3f65793c7d14c3f3307463d2b8e2ae7847678dc217211d8046c92237508731c3 
```
- 위 과정을 각 노드에서 진행한다.

