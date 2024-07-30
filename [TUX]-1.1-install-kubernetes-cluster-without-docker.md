Docker의 폐기: 쿠버네티스는 Docker를 사용하는 대신 containerd와 CRI-O와 같은 경량 런타임을 사용하는 방향으로 나아가고 있습니다. 쿠버네티스 1.20부터 Docker는 더 이상 기본 컨테이너 런타임으로 포함되지 않으며, 대신 containerd와 같은 런타임을 사용하도록 권장하고 있습니다.


- containerd 설치 및 설정:
containerd를 설치하고 설정하면, 쿠버네티스에서 containerd를 컨테이너 런타임으로 사용할 수 있습니다.

```
sudo apt-get update
sudo apt-get install containerd
```
쿠버네티스에서 containerd를 사용하도록 설정하려면, 쿠버네티스 설치 시 --container-runtime=remote 및 --container-runtime-endpoint 플래그를 사용합니다.

```
kubeadm init --container-runtime=remote --container-runtime-endpoint=unix:///run/containerd/containerd.sock
```
- CRI-O 설치 및 설정:
CRI-O를 설치하고 설정하면, 쿠버네티스에서 CRI-O를 사용할 수 있습니다.

```
sudo apt-get update
sudo apt-get install cri-o
```
쿠버네티스에서 CRI-O를 사용하도록 설정하려면, --container-runtime=remote 및 --container-runtime-endpoint 플래그를 사용합니다.

```
kubeadm init --container-runtime=remote --container-runtime-endpoint=unix:///var/run/
```