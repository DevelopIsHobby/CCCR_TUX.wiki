# VMs Creation
## VMs Spec
- Oracle VM VirtualBox
- CPU : 2
- Memory : 4096 MiB for Master Node, 2048 MiB for Worker Node
- OS : Ubuntu 22.04

## VMs Network
- **Network Common Configuration**
    - 192.168.56.0/24
    - NAT Network + HostOnly Network
- Master Node
    - 192.168.56.11
- Worker Node
    - 192.168.56.21
    - 192.168.56.22
    - 192.168.56.23

## Process
### 가상머신 사용
- 우분투 공식 홈페이지에서 Ubuntu 22.04 LTS 다운로드
- 가상머신 새로 만들기 클릭

![image](https://github.com/user-attachments/assets/dbb18efb-8c54-4239-9c25-5020ac055c98)
- 메모리 주의(마스터 노드, 워커노드)

![image](https://github.com/user-attachments/assets/2a137078-b712-4f22-9db4-1468fa7c198b)
- 네트워크 : NAT 네트워크는 가상머신끼리 모두 동일한 IP를 부여받아 통신이 불가능하다 -> 쿠버네티스 클러스터에서 노드끼리 통신이 안됨
- NAT Network는 서로 다른 IP 주소를 부여받아 노드끼리 통신이 가능해짐
- NAT로 하면 쿠버네티스 클러스터, Ceph스토리지가 제대로 만들어지지 않는다.

![image](https://github.com/user-attachments/assets/521a6b91-55a4-4605-8944-1bbe877e9204)
![image](https://github.com/user-attachments/assets/c7215771-c717-4881-8f03-3375c25efc72)
- 미러 주소 변경(안해도됨)

![image](https://github.com/user-attachments/assets/f58f1d05-0bbf-4065-96dc-c84f848cbede)
- USED DEVICES -> ubuntu-lv Size 22.99GB로 수정

![image](https://github.com/user-attachments/assets/40a427e2-1692-45d7-a280-d599952df9f7)
- 사용자 입력 후 실행

![image](https://github.com/user-attachments/assets/2800c25a-93cd-47b6-ad20-a7f2aa943845)
- 재부팅 후 우분투 실행 모습

![image](https://github.com/user-attachments/assets/ea4c2e1b-708d-428b-befa-72ae60331e05)
- 메모리 2048MB로 조절한 워커노드를 추가로 생성한다.



### Vagrant 사용   -> 네트워크가 NAT로 설정되어 있기 때문에 Kubespary가 아닌 Kubeadm을 이용해 설치할 경우 제대로 만들어지지 않음
1. Vagrant Install
```
# GPG 키 다운로드 및 저장
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# APT 소스 리스트에 HasiCrop 저장소 추가
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# 패키지 목록 갱신 및 Vagrant 설치
sudo apt update && sudo apt install vagrant
```

2. Vagrantfile 생성
```
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  $vm_provider = "virtualbox"
  // Vagrant Box는 가상머신을 빠르고 쉽게 설정할 수 있도록 미리 정의된 패키지
  $box_image = "ubuntu/jammy64"

  $vm_name_prefix = "kube"

  $number_of_control_planes = 1
  $number_of_nodes = 3

  $vm_subnet = "192.168.56"

  $vm_control_plane_cpus = 2
  $vm_control_plane_memory = 4096
  $vm_node_cpus = 2
  $vm_node_memory = 2048

  # Kubernetes Control Planes
  (1..$number_of_control_planes).each do |i|    // 반복문
    config.vm.define "#{$vm_name_prefix}-control#{i}" do |node|
      node.vm.box = $box_image
      node.vm.provider $vm_provider do |vm|
        vm.name = "#{$vm_name_prefix}-control#{i}"
        vm.cpus = $vm_control_plane_cpus
        vm.memory = $vm_control_plane_memory
      end
      node.vm.hostname = "#{$vm_name_prefix}-control#{i}"
      // 컨트롤러 네트워크는 192.168.56.1x
      node.vm.network "private_network", ip: "#{$vm_subnet}.1#{i}", nic_type: "virtio" 
    end
  end

  # Kubernetes Nodes
  (1..$number_of_nodes).each do |i|       // 반복문
    config.vm.define "#{$vm_name_prefix}-node#{i}" do |node|
      node.vm.box = $box_image
      node.vm.provider $vm_provider do |vm|
        vm.name = "#{$vm_name_prefix}-node#{i}"
        vm.cpus = $vm_node_cpus
        vm.memory = $vm_node_memory
      end
      node.vm.hostname = "#{$vm_name_prefix}-node#{i}"
      // 컨트롤러 네트워크는 192.168.56.2x
      node.vm.network "private_network", ip: "#{$vm_subnet}.2#{i}", nic_type: "virtio"
    end
  end

  // 저장소 변경 & SSH 명령어 실행
  // archive.ubuntu.com -> mirror.kakao.com(다운로드 속도가 더 빠름)
  # Change APT Repository & Enable SSH Password Authentication
  config.vm.provision "shell", inline: <<-SHELL
    // 저장소 변경
    sed -i 's/archive.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
    sed -i 's/security.ubuntu.com/mirror.kakao.com/g' /etc/apt/sources.list
    // ssh 인증을 키인증 -> 암호인증으로 변경, 암호 인증을 먼저 해야 키를 만들고 복사 가능
    // 키 인증을 하려면 키를 복사해야하는데, 이 때 먼저 암호 인증이 되어 있어야 한다.
    // 키 복제 후 다시 암호인증 -> 키 인증으로 돌아간다.
    sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
    sed -i 's/KbdInteractiveAuthentication no/KbdInteractiveAuthentication yes/g' /etc/ssh/sshd_config
    systemctl restart ssh
  SHELL
end
```

3. vagarnt 명령어
- ```vagrant plugin install vagrant-hostmanager```
- vagrant up
    - vagrant status
    - vagrant up
    - vagrant ssh
    - vagrant halt
    - vagrant snapshot save 

4. vagrant SSH
```
# SSH 키 생성
ssh-keygen -t ed25519

# SSH 키 복사
ssh-copy-id vagrant@192.168.56.11
ssh-copy-id vagrant@192.168.56.21
ssh-copy-id vagrant@192.168.56.22
ssh-copy-id vagrant@192.168.56.23
```

### SSH for VMs
- 키 생성
`ssh-keygen -t rsa -f ~/.ssh/id_tux`

- 생성된 키 확인
` ls -l ~/.ssh`

![image](https://github.com/user-attachments/assets/386328e7-fe04-4db6-86ae-e3214ad8321c)
- 키 복사
    - `ssh-copy-id user@192.168.56.11`
    - `ssh-copy-id user@192.168.56.21`
    - `ssh-copy-id user@192.168.56.22`
    - `ssh-copy-id user@192.168.56.23`
- SSH 접속
    - ssh user@[ IP ]
