Docker의 폐기: 쿠버네티스는 Docker를 사용하는 대신 containerd와 CRI-O와 같은 경량 런타임을 사용하는 방향으로 나아가고 있습니다. 쿠버네티스 1.20부터 Docker는 더 이상 기본 컨테이너 런타임으로 포함되지 않으며, 대신 containerd와 같은 런타임을 사용하도록 권장하고 있습니다.


# containerd 설치 및 설정

containerd를 설치하고 설정하면, 쿠버네티스에서 containerd를 컨테이너 런타임으로 사용할 수 있습니다.

```
sudo apt-get update
sudo apt-get install containerd
```

```
kubeadm init --container-runtime=remote --container-runtime-endpoint=unix:///run/containerd/containerd.sock
```
# CRI-O 설치 및 설정

CRI-O를 설치하고 설정하면, 쿠버네티스에서 CRI-O를 사용할 수 있습니다.


```

환경변수 입력(필수)

KUBERNETES_VERSION=v1.28
CRIO_VERSION=v1.28


# 필요 패키지 설치
apt-get update
apt-get install -y software-properties-common curl

# 쿠버네티스 저장소 추가
curl -fsSL https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/Release.key |
    gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/deb/ /" |
    tee /etc/apt/sources.list.d/kubernetes.list

# cri-o 저장소 추가
curl -fsSL https://pkgs.k8s.io/addons:/cri-o:/stable:/$CRIO_VERSION/deb/Release.key |
    gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://pkgs.k8s.io/addons:/cri-o:/stable:/$CRIO_VERSION/deb/ /" |
    tee /etc/apt/sources.list.d/cri-o.list

# 쿠버네티스, cri-o 패키지 설치
apt-get update
apt-get install -y cri-o kubelet kubeadm kubectl

# cri-o 서비스 시작
systemctl start crio.service

# init(적절한 옵션을 추가하여 적용)
kubeadm init
```


![image](https://github.com/user-attachments/assets/5c251f1c-782c-413e-9b44-a284115ea7ee)
