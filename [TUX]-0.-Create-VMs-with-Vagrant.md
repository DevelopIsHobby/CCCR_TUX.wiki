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
ssh-copy-id vagrant@192.168.56.23```