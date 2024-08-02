# 마스터 노드

## ansible 설치

sudo apt update

sudo apt install ansible


## ansible 설정

mkdir project

cd project

vi ansible.cfg

```
[defaults]                        
inventory = ./inventory
# 로그인할 user
remote_user = devops
# 비밀번호
ask_pass = false               
[privilege_escalation]         
# 루트권한 얻는지
become = true                
# 루트가 되는 방법
become_method = sudo    
become_user = root          
become_ask_pass = false
```

vi inventory

```
[control-node]
192.168.56.11
[worker-node]
192.168.56.21
192.168.56.22
192.168.56.23
[nodes:children]
control-node
worker-node
```

VM ubuntu 설치할 때 username을 devops로 입력한 경우

모든 노드에서

```
cat << EOF | sudo tee /etc/sudoers.d/devops
devops ALL=(ALL) NOPASSWD: ALL
EOF
```

마스터 노드에서

```
ssh-keygen -t rsa

ssh-copy-id devops@192.168.56.11
ssh-copy-id devops@192.168.56.21
ssh-copy-id devops@192.168.56.22
ssh-copy-id devops@192.168.56.23
```


