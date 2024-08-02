# 쿠버네티스 설치(도커 설치 X)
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
> 쿠버네티스 설치에 앞서 도커를 설치하는 경우가 있는데, 도커의 핵심 컨테이너 런타임 기능을 독립 실행형 구성요소로 확장한 것이 Containerd이기 때문에 도커의 컨테이너 런타임인 Containerd를 쿠버네티스의 컨테이너 런타임으로 사용 가능하기 때문이다.
>
> 도커를 설치하게 될 경우, 쿠버네티스 자체의 Containerd와 충돌이 발생하게 되므로, 도커를 설치하지 않는 방식으로 진행한다.
![image](https://github.com/user-attachments/assets/4707d072-b887-492f-a06f-b8d41227b04c)
(출처 : https://jbground.tistory.com/107)

```
#apt 업데이트
sudo apt-get update

#필수 패키지 설치
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
#공개키 다운로드
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 저장소 등록
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

#저장소 적용을 위한 apt 업데이트
sudo apt-get update

#containerd 패키지 설치
sudo apt-get install containerd

#설치 확인
sudo systemctl status containerd

#containerd 구성 파일 생성
sudo mkdir -p /etc/containerd

#containerd 기본 설정값으로 config.toml 생성
sudo containerd config default | sudo tee /etc/containerd/config.toml

#config.toml 파일 수정
vi /etc/containerd/config.toml

# cgroup driver(runc) 사용하기 설정
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true

#수정사항 적용 및 재실행
sudo systemctl restart containerd

```
![image](https://github.com/user-attachments/assets/0c7ccd46-a8cd-496a-b698-a243e8cf3f9d)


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

![image](https://github.com/user-attachments/assets/17f3d894-7728-467d-9525-e5efc0bbee3b)
- 노드의 Internal IP를 192.168.56.0/24 으로 변경하자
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

![image](https://github.com/user-attachments/assets/9ff78177-6907-4265-8431-c829db50e117)
- 이제 생성된 파드를 확인해본다.

![image](https://github.com/user-attachments/assets/a65da118-6576-408e-b2d5-72405506c7fd)
- Calico Node의 상태가 0/1 running인 상태
- `kubectl describe pods -n kube-system [ Pod Id ]`

![image](https://github.com/user-attachments/assets/2581f614-1947-4377-ae63-dba8e2d3be29)
```
kubectl describe pod calico-node-65tld -n kube-system
...
calico/node is not ready: BIRD is not ready: BGP not established with <node-ip>
```
- BIRD는 `Calico`의 모듈 중 하나로 쿠버네티스의 모든 노드에서 실행되는 BGP 데몬 프로세스이다. 
- BGP는 `Border Gateway Protocol`의 약자로, 네트워크 상의 A지점에서 B지점으로 가는 최단 경로를 탐색하기 위해 라우터들이 주고받는 라우팅 정보를 정의하는 프로토콜이다. BIRD는 `Calico`에서 노드 별로 네트워크 라우팅 정보를 갱신한다.
- `Clico`는 내부적으로 목적지 파드가 위치한 노드를 찾기 위해 BGP 프로토콜을 활용한다. 따라서 BGP 피어링을 위한 179번 포트에 대한 방화벽 정책을 허용해야한다.
```
sudo firewall-cmd --permanent --zone=public --add-port=179/tcp
sudo firewall-cmd --reload
```
![image](https://github.com/user-attachments/assets/2c2016c6-dedd-444d-b043-2a7752be9480)
- 모든 파드가 활성화된 모습


## Worker Node 등록
### 마스터 노드에서 kubeadm init을 통해 생성한 join 명령어를 이용하여 워커 노드 등록
```
sudo kubeadm join 192.168.56.21:6443 --token ufihxz.wdmlmck94uy22f7e --discovery-token-ca-cert-hash sha256:3f65793c7d14c3f3307463d2b8e2ae7847678dc217211d8046c92237508731c3 
```
- 위 과정을 각 노드에서 진행한다.


## Yona guide에 따른 쿠버네티스 설치(도커 설치)
- 도커 설치
```
# docker 설치

sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release apt-transport-https

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Cgroup를 systemd로 설정
cat << EOF | sudo tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF

sudo systemctl restart docker
sudo systemctl enable docker

# 일반유저 Docker 사용
sudo usermod -aG docker $USER
sudo su - $USER
groups $USER

sudo apt-get install -y bash-completion
sudo curl https://raw.githubusercontent.com/docker/docker-ce/master/components/cli/contrib/completion/bash/docker -o /etc/bash_completion.d/docker.sh
```
- K8s설치
```
# K8s 설치
# swap 해제
sudo swapoff -a
sudo sed -i '/\/swap.img/d' /etc/fstab 


# 네트워크 설정
cat << EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay 
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

cat << EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# Containerd config 수정
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed  -i 's/ SystemdCgroup = false/ SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd

# K8s 설치
sudo apt-get update
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

echo 'source <(kubectl completion bash)' >>~/.bashrc
kubectl completion bash >/etc/bash_completion.d/kubectl
```
- K8s클러스터 구성
- Control 노드 세팅
```
MASTER_IP=`hostname -I | awk '{print $1}'`
echo $MASTER_IP
sudo kubeadm init --apiserver-advertise-address="${MASTER_IP}" --pod-network-cidr "10.244.0.0/16"

# 사용자 인증 설정
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# CNI 구성

curl -sSL https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml | kubectl apply -f -
```
- Woker 노드 세팅
```
sudo kubeadm join <Control Node IP>:6443 --token <Token> \
  --discovery-token-ca-cert-hash <Hash>
ex)sudo kubeadm join 192.168.1.192:6443 --token wpqn43.mn2mnm56mgzijgrb \
  --discovery-token-ca-cert-hash sha256:a12554e8f2be45d7329b252dfa9035c54afe98ca09e2df631ae7e452c889a243
```

