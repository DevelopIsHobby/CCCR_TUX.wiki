# 사전 준비 작업

### 모든 노드에서

```
cat << EOF | sudo tee /etc/sudoers.d/$(whoami)
$(whoami) ALL=(ALL) NOPASSWD: ALL
EOF
```

### 마스터 노드에서

```
ssh-keygen -t rsa

ssh-copy-id $(whoami)@192.168.56.11
ssh-copy-id $(whoami)@192.168.56.21
ssh-copy-id $(whoami)@192.168.56.22
ssh-copy-id $(whoami)@192.168.56.23

```

## ansible 설치

sudo apt update

sudo apt install ansible


## 사용자의 홈 디렉토리에서

git clone https://github.com/ax0413/ansible

ansible-playbook cluster.yaml 명령어로 실행해주면 된다

아래의 내용은 구성파일

------------------------------------

vi ansible.cfg

```
[defaults]                        
inventory = ./inventory
remote_user = devops
ask_pass = false               
[privilege_escalation]         
become = true                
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
    - name: Set docker architecture variable
      set_fact:
        docker_arch: "{{ 'arm64' if ansible_facts['architecture'] == 'aarch64' else 'amd64' }}"

    - name: Add Docker APT repository
      apt_repository:
        repo: deb [arch={{ docker_arch }}] https://download.docker.com/linux/ubuntu {{ ansible_lsb.codename }} stable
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
          command: sed -i 's/ SystemdCgroup = false/ SystemdCgroup = true/' /etc/containerd/config.toml
        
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

master.yaml
```
---
- name: Set up Kubernetes master node
  hosts: control
  become: no
  vars:
    master_ip: "{{ ansible_host }}"
    pod_network_cidr: "10.244.0.0/16"
    homedir: "{{ ansible_env.HOME }}"
    userid: "{{ ansible_user_id }}"
    groupid: "{{ ansible_user_gid }}"

  tasks:
    - name: Initialize Kubernetes master
      command: >
        kubeadm init
        --apiserver-advertise-address={{ master_ip }}
        --pod-network-cidr={{ pod_network_cidr }}
      become: yes
      ignore_errors: yes

    - name: Ensure directory exists
      file:
        path: "{{ homedir }}/.kube"
        state: directory
        mode: '0755'

    - name: Copy admin.conf file
      become: yes
      fetch:
        src: /etc/kubernetes/admin.conf
        dest: "{{ homedir }}/.kube/config"
        flat: yes

    - name: Ensure the kubeconfig file has the correct owner
      become: yes
      file:
        path: "{{ homedir }}/.kube/config"
        owner: "{{ userid }}"
        group: "{{ groupid }}"
        state: file
        mode: '0644'

    - name: Apply Calico CNI
      shell: curl -sSL https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml | kubectl apply -f -

```


worker.yaml

```
---
- name: Join Kubernetes cluster
  hosts: control, worker
  become: no
  tasks:
    - name: Get token and cert hash from the master
      shell: |
        MASTER_IP=$(kubectl cluster-info | grep 'Kubernetes control plane' | awk '{print $NF}' | sed -E 's/https?:\/\/([^:]+):.*/\1/')
        MASTER_IP=$(echo $MASTER_IP | sed 's/\x1b\[[0-9;]*m//g')
        TOKEN=$(kubeadm token list | grep 'token' | awk '{print $1}')
        CA_CERT_HASH=$(openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der | sha256sum | awk '{print "sha256:" $1}')
        echo $MASTER_IP
        echo $TOKEN
        echo $CA_CERT_HASH
      register: k8s_info
      when: "'control' in group_names"

    - name: Join the Kubernetes cluster
      set_fact:
        master_ip: "{{ k8s_info.stdout_lines[0] }}"
        token: "{{ k8s_info.stdout_lines[1] }}"
        ca_cert_hash: "{{ k8s_info.stdout_lines[2] }}"
      when: "'control' in group_names"

    - name: Join the Kubernetes cluster
      copy:
        content: "kubeadm join {{ master_ip }}:6443 --token {{ token }} --discovery-token-ca-cert-hash {{ ca_cert_hash }}"
        dest: "{{ playbook_dir }}/kubeadm_join.sh"
      when: "'control' in group_names"

    - name: Fetch kubeadm file
      fetch:
        src: "{{ playbook_dir }}/kubeadm_join.sh"
        dest: /tmp
        flat: yes
      when: "'worker' in group_names"

    - name: Execute file
      command: /bin/bash /tmp/kubeadm_join.sh
      become: yes
      when: "'worker' in group_names"

    - name: Delete file
      file:
        path: /tmp/kubeadm_join.sh
        state: absent
      ignore_errors: yes
      when: "'worker' in group_names"

    - name: Ensure kubelet is started
      service:
        name: kubelet
        state: started
        enabled: yes
      when: "'worker' in group_names"
      become: yes
```

ceph.yaml

```
---
- name: Deploy Rook on Kubernetes
  hosts: control
  become: no
  tasks:
    - name: git clone rook
      command: git clone --single-branch --branch v1.14.8 https://github.com/rook/rook.git
      args:
        chdir: "{{ playbook_dir }}"
    - name: Create CRDs, common, and operator
      command: kubectl apply -f crds.yaml -f common.yaml -f operator.yaml
      args:
        chdir: "{{ playbook_dir }}/rook/deploy/examples"

    - name: Create Rook cluster
      command: kubectl apply -f cluster.yaml
      args:
        chdir: "{{ playbook_dir }}/rook/deploy/examples"

    - name: Apply Rook CSI RBD StorageClass
      command: kubectl apply -f storageclass.yaml
      args:
        chdir: "{{ playbook_dir }}/rook/deploy/examples/csi/rbd"

    - name: Apply dashboard-loadbalancer.yaml
      command: kubectl apply -f dashboard-loadbalancer.yaml
      args:
        chdir: "{{ playbook_dir }}/rook/deploy/examples"

```

machbase.yaml

```
---
- name: install DB
  hosts: control
  become: no
  tasks:
    - name: apply machbase.yaml
      command: kubectl apply -f machbase-neo.yaml
      args:
        chdir: "{{ playbook_dir }}/machbase"

```