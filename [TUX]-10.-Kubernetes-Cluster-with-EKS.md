## IAM 
- 사용자 생성
- CSV 파일 다운로드(엑세스ID/엑세스키)

![image](https://github.com/user-attachments/assets/4168f87f-fe77-466b-93fc-89cffa5ec8f6)
- 사용자 그룹 생성(관리자 권한 부여)

![image](https://github.com/user-attachments/assets/ad05f240-6006-47f9-98c3-3f3aaabe86dc)
![image](https://github.com/user-attachments/assets/c7ccd509-54cd-4978-8ab3-2df861cf5512)

![image](https://github.com/user-attachments/assets/379de0f9-ced2-4475-b64b-08ca8eab5eae)
- 계정 설정 -> 편집 -> 사용자지정 -> 기본값 -> 변경사항 저장

- 사용자로 로그인

![image](https://github.com/user-attachments/assets/dce764cd-1fcb-4e0a-9eaf-a21e31acf8f4)
- 엑세스키 만들기 클릭

![image](https://github.com/user-attachments/assets/651e0704-1707-4c70-bff3-76fe47f3893a)
![image](https://github.com/user-attachments/assets/95e31041-34ba-4742-befe-6652c07b3bef)
- .csv 파일 다운로드 
```
scp eks-manager_accessKeys.csv  user@192.168.56.41:/home/user/terraform/
vim eks-manager_accessKeys.csv
```
```
Access key ID,Secret access key
AKIAYVAKEC6D2IEIDMFY,jz4XIO5aBNr1aCvr1MP/Yr5W/oLdvBpLgbFsQloz
```
```
aws configure
```
![image](https://github.com/user-attachments/assets/fdd41f7e-6629-44f2-8f49-ae07d7cddfcb)


## EKS 구성
```
# aws 명령어 설치
sudo apt  install awscli
sudo apt-get install -y unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install    # 압축이 풀린 파일들을 실행하여 aws 설치
/usr/local/bin/aws --version    # verison check
```
![image](https://github.com/user-attachments/assets/c5e3c105-3792-411d-a9cd-8b81d4aa5d1c)
```
# Ektcl 설치
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```
![image](https://github.com/user-attachments/assets/51c876e3-20e2-4239-85c1-feb8404dfef3)
```
 # kubectl 설치
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl   
chmod +x ./kubectl
mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$PATH:$HOME/bin
echo 'export PATH=$PATH:$HOME/bin' >> ~/.bashrc
kubectl version --client
```
![image](https://github.com/user-attachments/assets/23f0e44b-bb67-4904-86d6-d1f665278edd)
- AWS콘솔에서 EC2 -> 키 페어 -> 키 페어 생성 클릭

![image](https://github.com/user-attachments/assets/103fd6da-9310-41d8-8d68-d1e0e94b07bb)
- scp k8s-login-key.pem   user@192.168.56.41:/home/user/.ssh

```
eksctl create cluster \
--name k8s-eks \
--region ap-northeast-2 \
--with-oidc \
--ssh-access \
--ssh-public-key k8s-login-key \
--node-type t3.medium \
--node-volume-size=30 \
--nodes 3 \
--managed
```
![image](https://github.com/user-attachments/assets/6a596139-19fb-4c05-9726-400fed542829)
- AWS에서 EC2 확인
    - node : 3개
    - cpu : 노드 당 2cores
    - memory : 노드 당 4GB
    - OS : Amazon Linux2
    - disk : 30GiB

![image](https://github.com/user-attachments/assets/60de121f-49db-4e6b-bf6f-828f8c7eb18b)
```
kubectl get nodes
```
![image](https://github.com/user-attachments/assets/e1289bca-f517-4928-af3a-95b74395d5ee)
```
kubectl get pod --all-namespaces
```
![image](https://github.com/user-attachments/assets/8a88cab3-d328-4de7-9e93-1c8dee6a61cf)
```
kubectl create deployment hello --image=gcr.io/google-samples/hello-app:1.0
kubectl expose deployment hello --type=LoadBalancer --port 8080
kubectl get all
```
![image](https://github.com/user-attachments/assets/56977fd9-2140-4705-9fcd-21d16c2d5c98)
- local k8s와 달리 metallb가 없어도 loadbalancer type으로 external-ip가 할당된다.

```
# EKS 삭제
eksctl delete cluster --name k8s-eks
```