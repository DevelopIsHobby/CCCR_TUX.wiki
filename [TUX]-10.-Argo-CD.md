## Argo CD 설명

Argo CD는 Kubernetes 클러스터의 배포 및 애플리케이션 관리를 위한 오픈 소스 툴입니다. Argo CD는 "GitOps" 원칙을 기반으로 하여, 애플리케이션의 상태를 Git 저장소에 정의하고 이 저장소를 통해 배포 및 관리를 수행합니다.

주요 특징은 다음과 같습니다:

- GitOps 원칙: Argo CD는 Git을 단일 진실의 원천으로 사용합니다. 애플리케이션의 전체 구성 및 상태를 Git 저장소에 정의하고, 이를 기반으로 Kubernetes 클러스터의 상태를 관리합니다.

- 자동화된 배포: Git에 커밋이 발생하면 Argo CD가 자동으로 이를 감지하여 Kubernetes 클러스터에 변경 사항을 배포합니다. 이를 통해 일관된 배포와 빠른 롤백이 가능합니다.

- 웹 UI와 CLI 지원: Argo CD는 웹 기반 대시보드와 명령줄 인터페이스(CLI)를 제공하여 애플리케이션의 상태를 시각적으로 모니터링하고 관리할 수 있습니다.

- 다양한 배포 전략: Blue/Green 배포, Canary 배포 등 다양한 배포 전략을 지원하여 유연한 배포 및 롤백이 가능합니다.


## minikube 설치 (테스트 목적, 선택적)

Minikube는 로컬 환경에서 Kubernetes 클러스터를 쉽게 설정하고 실험할 수 있도록 도와주는 오픈 소스 툴입니다. 주로 개발자와 운영팀이 Kubernetes를 배워보고 실험할 때 유용하게 사용됩니다. Minikube를 사용하면 Kubernetes의 핵심 기능을 로컬 머신에서 간편하게 테스트할 수 있습니다.

minikube를 사용하기 위해서는 Docker, Kubectl이 준비되어 있어야 한다

**가상머신이 아니라 호스트에서 설치를 해야 한다**


Ubuntu 에서 minikube 설치(amd64 기준)
```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# minikube 설치 확인
minikube version

# minikube 실행(도커 활용)
minikube start --driver=docker

# 쿠버네티스 노드에 추가 되었는지 확인
kubectl get nodes
```
![image](https://github.com/user-attachments/assets/1b5d14e3-22a3-456a-a8d7-f6bd470716bd)

![image](https://github.com/user-attachments/assets/c392c4f6-4bd8-4d5b-9687-276f777b591a)


## Argo CD 설치

**minikube를 사용한다면 호스트에서, 아니면 가상머신에서 진행**

공식문서: https://argo-cd.readthedocs.io/en/stable/getting_started/

```
# argocd 네임스페이스 생성
kubectl create namespace argocd

# Argo CD 설치
kubectl create -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 서비스 타입 변경 (LoadBalancer도 가능)
kubectl patch services argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'

# 서비스 접근 방법 확인
kubectl get services argocd-server -n argocd

```
![image](https://github.com/user-attachments/assets/ea1abcf0-3ee2-47c3-b1cc-bc5624e85d6c)

NodePort 또는 Loadbalancer를 통해 웹 브라우저에서 접속한다

로그인

- id: admin

- passwd: 다음의 명령어로 확인

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo


(자체 서명 인증서로 인한 경고는 무시하여 진행)


## Argo CD와 git repo 연동

```
# 테스트 파일을 git 저장소에서 가져온다

git clone https://github.com/ax0413/argo-test

# 쿠버네티스에서 실행

kubectl apply -f argo-test/deployment.yaml -f argo-test/service.yaml

```

작업이 완료되었으면 Argo 서비스에 웹 브라우저로 접속한다

applications - +new app

![image](https://github.com/user-attachments/assets/dc243a57-dad0-48fb-b102-fc2a8daf4c64)

![image](https://github.com/user-attachments/assets/d29e96b0-c23e-496f-adc5-c80f5c93096e)

동기화시킬 git 저장소 주소를 입력한다 (git clone한 저장소 주소)

**path에 . 을 입력한다**

![image](https://github.com/user-attachments/assets/f56055c3-b76a-420a-9ccf-d88a7fce5859)

클러스터 url

https://kubernetes.default.svc

네임스페이스(관리할 파드가 있는 곳)

default

작성이 완료되면 위에 있는 create 클릭


![image](https://github.com/user-attachments/assets/07b345fa-c5d1-4eb2-b3b3-09afd3c1b43d)


![image](https://github.com/user-attachments/assets/3a270e81-a155-492d-b0e6-9170279ab4a0)

연동이 완료되었다

이제 git 저장소에 변동이 발생하면 이를 감지하여 자동으로 배포를 한다


## Argo CD 작동 테스트(git 저장소 변경)

git 저장소에 있는 service.yaml 파일을 수정하여

서비스 타입을 NodePort에서 LoadBalancer로 변경한다

단순한 서비스 타입의 변경이므로 구조의 변화는 보이지 않는다

HISTORY AND ROLLBACK 버튼을 클릭하면

![image](https://github.com/user-attachments/assets/cf500657-609f-4fc5-9188-aa47160bcdea)

service.yaml 파일의 변경사항이 배포되었음을 확인할 수 있다

또는 서비스를 클릭하여 event를 확인하면

![image](https://github.com/user-attachments/assets/33ef26d6-66b8-43c1-a805-0fe585c33f25)

NodePort -> LoadBalancer 변경 기록을 확인할 수 있다

![image](https://github.com/user-attachments/assets/16e7f5d9-a597-421d-9bef-7bf65e9358ae)

쿠버네티스에서도 변경 된 것을 확인


## 애플리케이션 삭제

delete 버튼을 누르면 삭제할 수 있다

foreground 또는 background를 선택하면 쿠버네티스에서도 함께 삭제가 된다

non-cascading을 누르면 argo에서만 삭제가 된다

![image](https://github.com/user-attachments/assets/018609d2-0fcf-4216-b2e7-b90501858c99)
