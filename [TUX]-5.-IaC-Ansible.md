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

docker.yaml

ansible-playbook docker.yaml

```
---
- name: Install Docker
  hosts: nodes
  become: yes
  tasks:
    - name: Install required packages
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - apt-transport-https
        - ca-certificates
        - curl
        - gnupg
        - lsb-release

    - name: Add Docker GPG key
      apt_key:
        url: https://download.docker.com/linux/ubuntu/gpg
        state: present

    - name: Add Docker APT repository
      apt_repository:
        repo: deb [arch=amd64] https://download.docker.com/linux/ubuntu {{ ansible_lsb.codename }} stable
        state: present

    - name: Install Docker
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - docker-ce
        - docker-ce-cli
        - containerd.io
        - docker-compose-plugin

    - name: Configure Docker Daemon
      template:
        src: daemon.json.j2
        dest: /etc/docker/daemon.json
      notify: Restart Docker


    - name: Start and enable Docker service
      service:
        name: docker
        state: started
        enabled: yes

  handlers:
    - name: Restart Docker
      service:
        name: docker
        state: restarted

```

templates/daemon.json.j2
```
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
```
templates/k8s-module.j2
```
overlay 
br_netfilter
```

templates/k8s-sysctl.j2
```
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
```

k8s.yaml

```
---
- name: Install Kubernetes
  hosts: nodes
  become: true
  tasks:
    - name: Swap off and remove swap entry
      block:
        - name: Turn off swap
          command: swapoff -a

        - name: Remove swap entry from fstab
          lineinfile:
            path: /etc/fstab
            regexp: '/swap.img'
            state: absent

    - name: Deploy module-conf file
      template:
        src: k8s-module.j2
        dest: /etc/modules-load.d/k8s.conf

    - name: Deploy sysctl-conf file
      template:
        src: k8s-sysctl.j2
        dest: /etc/sysctl.d/k8s.conf

    - name: Configure network settings
      block:
        - name: Load kernel modules for Kubernetes
          modprobe:
            name: "{{ item }}"
          loop:
            - overlay
            - br_netfilter
        - name: Apply sysctl settings
          command: sysctl --system

    - name: Configure containerd
      block:
        - name: Ensure containerd config directory exists
          file:
            path: /etc/containerd
            state: directory

        - name: Create containerd default config
          command: containerd config default
          register: containerd_config

        - name: Set containerd config
          copy:
            content: "{{ containerd_config.stdout }}"
            dest: /etc/containerd/config.toml

        - name: Update containerd config to use systemd cgroup
          lineinfile:
            path: /etc/containerd/config.toml
            regexp: '^SystemdCgroup = false'
            line: 'SystemdCgroup = true'

        - name: Restart containerd service
          service:
            name: containerd
            state: restarted

    - name: Install Kubernetes
      block:
        - name: Add Kubernetes apt key
          apt_key:
            url: https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key
            state: present
            keyring: /etc/apt/keyrings/kubernetes-apt-keyring.gpg

        - name: Add Kubernetes repository
          apt_repository:
            repo: 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /'
            state: present

        - name: Update apt cache
          apt:
            update_cache: yes

        - name: Install Kubernetes packages
          apt:
            name:
              - kubelet
              - kubeadm
              - kubectl
            state: present
            update_cache: yes

        - name: Hold Kubernetes packages
          apt:
            name:
              - kubelet
              - kubeadm
              - kubectl
            state: fixed

    - name: Configure kubectl bash completion
      shell: kubectl completion bash | tee /etc/bash_completion.d/kubectl

    - name: Reload bash
      shell: /bin/bash -c "source ~/.bashrc"
```

