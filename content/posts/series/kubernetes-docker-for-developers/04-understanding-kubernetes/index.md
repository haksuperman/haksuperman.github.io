---
title: 쿠버네티스 이해하기
linkTitle: 2.1. 쿠버네티스 이해하기
date: '2026-12-29T19:59:45+09:00'
draft: false
collection: series
seriesId: kubernetes-docker-for-developers
seriesOrder: 40
tags:
- Kubernetes
- kubeadm
- Vagrant
- kubectl
---

## 1. 왜 쿠버네티스일까?

컨테이너 오케스트레이션을 제공했던 대표적인 솔루션은 다음과 같다.

- 도커 스웜(Docker Swarm)
- 메소스(Mesos)
- 노마드(Nomad)
- 쿠버네티스(Kubernetes)

솔루션 마다의 장단점은 다음과 같다.

### 1.1. 도커 스웜(Docker Swarm)

간단하게 설치 가능하며, 사용하기도 간단하다.

그만큼 기능이 다양하지 않아 대규모 환경에 적용하려면 사용자의 환경을 변경해야할 수 있다.

따라서 소규모 환경에서는 유용하지만, 대규모 환경에서는 적합하지 않다. 또한 도커에 포함되어 배포되기 때문에 원하는 컨테이너 런타임을 선택하여 사용할 수 없다는 등 제약 사항이 존재한다.

### 1.2. 메소스(Mesos)

아파치(Apache) 오픈소스 프로젝트이다.

2016년 DC/OS의 지원으로 매우 간결해 졌으나, 메소스의 기능을 활용하기 위해서는 분산 관리 시스템과 연동해야 한다. 따라서 여러 가지 솔루션을 유기적으로 구성해야 하는 부담이 있다.

또한, 개발 활동이 줄어들다가, 2025년 아파치 애틱(Apache Attic)으로 공식 이관하면서 더 이상 개발 및 유지보수가 되지 않는 상태로 되었으며, 커뮤니티를 통한 문제 해결도 기대하기 어렵다.

### 1.3. 노마드(Nomad)

베이그런트를 개발한 Hashcorp의 컨테이너 오케스트레이션으로, 간단한 구성으로 오케스트레이션 환경을 제공한다.

하지만 도커 스웜과 마찬가지로 기능이 부족하여 가볍고 간단한 기능이 필요한 환경에서 권장된다.

Hashcorp의 테라폼(Terraform), 콘술(Consul), 볼트(Vault)와의 연동이 원활하다.

### 1.4. 쿠버네티스(Kubernetes)

다양한 형태의 쿠버네티스가 지속적으로 계속 발전하고 있어 컨테이너 오케스트레이션을 넘어 IT 인프라 자체를 컨테이너화하고, 컨테이너화된 인프라 제품군을 쿠버네티스 위에서 동작할 수 있게 한다.

즉, 거의 모든 벤더와 오픈 소스 진영에서 쿠버네티스를 지원하고 그에 맞게 통합 개발하고 있다.

## 2. 쿠버네티스 구성 방법

쿠버네티스를 구성하는 방법은 크게 세 가지가 있다.

1. 관리형 쿠버네티스 (AWS의 EKS, GCP의 GKE 등)
2. 설치형 쿠버네티스 (레드햇의 Openshift, VMWare의 Tanzu 등)
3. 쿠버네티스 클러스터 구성 도구 (kubeadm, kubespray, kOps, Terraform 등)

## 3. 쿠버네티스 구성하기

여기서는 사용자 설정이 가장 많이 필요하지만 그만큼 자유도가 높은 kubeadm으로 구성할 것이다.

1. GitHub 실습 Repository 다운로드
2. `Vagrantfile` : 베이그런트 프로비저닝을 위한 정보를 담고 있는 메인 파일
    
    → `vagrant up` 명령으로 가상 머신을 생성하고, 쿠버네티스 클러스터 구성을 위한 파일을 호출해 자동으로 구성
    
    ```ruby
    # -*- mode: ruby -*-
    # vi: set ft=ruby :
    
    ## configuration variables ##
    # max number of worker nodes
    N = 3
    # each of components to install
    k8s_V    = '1.36.0-1.1'                   # Kubernetes
    ctrd_V   = '2.2.3-1~ubuntu.24.04~noble'  # Containerd
    ## /configuration variables ##
    
    Vagrant.configure("2") do |config|
    
      #====================#
      # Control-Plane Node #
      #====================#
    
        config.vm.define "cp-k8s-#{k8s_V[0..5]}" do |cfg|
          cfg.vm.box = "sysnet4admin/Ubuntu-k8s"
          cfg.vm.box_url = "https://box.kuberneteslab.dev/sysnet4admin/Ubuntu-k8s"
          cfg.vm.provider "virtualbox" do |vb|
            vb.name = "cp-k8s-#{k8s_V[0..5]}(github_SysNet4Admin)"
            vb.cpus = 2
            vb.memory = 4096
            vb.customize ["modifyvm", :id, "--groups", "/Book-k8s-U#{k8s_V[0..5]}-ctrd-#{ctrd_V[0..2]}(github_SysNet4Admin)"]
          end
          cfg.vm.host_name = "cp-k8s"
          cfg.vm.network "private_network", ip: "192.168.1.10"
          cfg.vm.network "forwarded_port", guest: 22, host: 60010, auto_correct: true, id: "ssh"
          cfg.vm.synced_folder "../data", "/vagrant", disabled: true
          cfg.vm.provision "shell", path: "k8s_env_build.sh", args: [ N, k8s_V[0..3] ]
          cfg.vm.provision "shell", path: "k8s_pkg_cfg.sh", args: [ k8s_V, ctrd_V, "CP"]
          cfg.vm.provision "shell", path: "controlplane_node.sh", args: [ k8s_V[0..5] ]
        end
    
      #==============#
      # Worker Nodes #
      #==============#
    
      (1..N).each do |i|
        config.vm.define "w#{i}-k8s-#{k8s_V[0..5]}" do |cfg|
          cfg.vm.box = "sysnet4admin/Ubuntu-k8s"
          cfg.vm.box_url = "https://box.kuberneteslab.dev/sysnet4admin/Ubuntu-k8s"
          cfg.vm.provider "virtualbox" do |vb|
            vb.name = "w#{i}-k8s-#{k8s_V[0..5]}(github_SysNet4Admin)"
            vb.cpus = 1
            vb.memory = 2048
            vb.customize ["modifyvm", :id, "--groups", "/Book-k8s-U#{k8s_V[0..5]}-ctrd-#{ctrd_V[0..2]}(github_SysNet4Admin)"]
          end
          cfg.vm.host_name = "w#{i}-k8s"
          cfg.vm.network "private_network", ip: "192.168.1.10#{i}"
          cfg.vm.network "forwarded_port", guest: 22, host: "6010#{i}", auto_correct: true, id: "ssh"
          cfg.vm.synced_folder "../data", "/vagrant", disabled: true
          cfg.vm.provision "shell", path: "k8s_env_build.sh", args: [ N, k8s_V[0..3] ]
          cfg.vm.provision "shell", path: "k8s_pkg_cfg.sh", args: [ k8s_V, ctrd_V, "W" ]
          cfg.vm.provision "shell", path: "worker_nodes.sh"
        end
      end
    
    end
    ```
    
    - 6번째 줄
        - 쿠버네티스에서 작업을 수행할 워커 노드의 수를 변수(N = 3)으로 받는다.
        - 해당 변수를 `args: [ N, k8s_V[0..3] ]`에서 k8s_env_build.sh로 넘긴다.
    - 8번째 줄
        - 쿠버네티스 버전을 선택할 수 있도록 변수(`k8s_V = ‘1.36.0-1.1’`)로 저장한다.
    - 18/22/25/41/45/47번째 줄
        - 현재 쿠버네티스 버전과 이와 연관된 버전을 명시적으로 표시한다. (VirtualBox에서 손쉽게 확인할 수 있도록)
    - 31번째 줄
        - 쿠버네티스를 위한 환경을 구성한다.
        - `args: N` 코드는 워커 노드 수를 인자로 넘겨서 구성한다.
        - `args: [ N, k8s_V[0..3] ]` 코드는 워커 노드 수와 쿠버네티스 버전을 인자로 넘긴다.
    - 32/55번째 줄
        - `args: [ k8s_V, ctrd_V, "CP"]` 또는 `args: [ k8s_V, ctrd_V, "W" ]` 코드를 추가해 쿠버네티스 버전 정보(k8s_V)와 Containerd 버전 정보(ctrd_V)를 k8s_pkg_cfg.sh로 넘겨서 각 버전에 적합한 쿠버네티스 설치 패키지를 구성한다.
        - 세 번째 인자인 CP 또는 W 문자는 k8s_pkg_cfg.sh에 변수로 전달하여 조건문으로 Control Plane/Worker Node로 분기 처리한다.
    - 33/56번째 줄
        - 쿠버네티스 Control Plane 노드를 구성할 controlplane_node.sh와 Worker Node 구성을 위한 worker_nodes.sh 코드이다.
3. `k8s_env_build.sh` : kubeadm으로 쿠버네티스를 설치하기 위한 사전 조건을 설정하는 스크립트 파일
    
    ```bash
    #!/usr/bin/env bash
    
    # avoid 'dpkg-reconfigure: unable to re-open stdin: No file or directory'
    export DEBIAN_FRONTEND=noninteractive
    
    # swapoff -a to disable swapping
    swapoff -a
    # sed to comment the swap partition in /etc/fstab (Rmv blank)
    sed -i.bak -r 's/(.+swap.+)/#\1/' /etc/fstab
    
    # add kubernetes repo
    curl \
      -fsSL https://pkgs.k8s.io/core:/stable:/v$2/deb/Release.key \
      | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    echo \
      "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
      https://pkgs.k8s.io/core:/stable:/v$2/deb/ /" \
      | sudo tee /etc/apt/sources.list.d/kubernetes.list
    
    # add docker-ce repo with containerd
    curl -fsSL \
      https://download.docker.com/linux/ubuntu/gpg \
      -o /etc/apt/keyrings/docker.asc
    echo \
      "deb [arch=$(dpkg --print-architecture) \
      signed-by=/etc/apt/keyrings/docker.asc] \
      https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
      | tee /etc/apt/sources.list.d/docker.list > /dev/null
    
    # enable IPv4 packet forwarding between interfaces
    echo 1 > /proc/sys/net/ipv4/ip_forward
    # pass bridged packets through iptables (br_netfilter)
    modprobe br_netfilter
    
    # local small dns & vagrant cannot parse and delivery shell code.
    echo "127.0.0.1 localhost" > /etc/hosts # localhost name will use by calico-node
    echo "192.168.1.10 cp-k8s" >> /etc/hosts
    for (( i=1; i<=$1; i++  )); do echo "192.168.1.10$i w$i-k8s" >> /etc/hosts; done
    ```
    
    - 7번째 줄
        - 쿠버네티스의 설치 요구 조건을 맞추기 위해 스왑되지 않도록 한다.
    - 9번째 줄
        - 시스템이 다시 시작되더라도 스왑되지 않도록 설정한다.
    - 12~18번째 줄
        - 쿠버네티스를 내려받을 Repository를 설정한다.
    - 21~29번째 줄
        - Containerd와 Docker를 내려받을 Repository를 설정한다.
    - 32번째 줄
        - 리눅스 커널의 IPv4 패킷 포워딩을 활성화한다.
        - 노드가 자신이 목적지가 아닌 패킷을 받아도 다른 NIC로 전달하도록 하는 설정으로, 파드가 다른 파드나 외부 네트워크와 통신하기 위해 반드시 필요한 설정이다.
    - 34번째 줄
        - br_netfilter 커널 모듈을 불러온다.
        - 리눅스 브리지를 통과하는 패킷도 iptables 규칙을 거치게 되므로 파드의 통신을 iptables로 제어하게 된다.
        - kube-proxy를 nftables 모드로 구성하면 iptables 대신 nftables로 통신을 제어할 수 있다.
    - 37~39번째 줄
        - 쿠버네티스 안에서 노드 간 Hostname으로 통신할 수 있도록 각 노드의 Hostname과 IP를 /etc/hosts에 설정한다.
        - 이때, Vagrantfile에서 넘겨받은 N 변수로 전달된 노드 수에 맞게 동적으로 생성한다.
4. `k8s_pkg_cfg.sh` : 클러스터 구성을 위한 가상 머신에 설치되어야 할 의존성 패키지를 명시
    
    ```bash
    #!/usr/bin/env bash
    
    # avoid 'dpkg-reconfigure: unable to re-open stdin: No file or directory'
    export DEBIAN_FRONTEND=noninteractive
    
    # update package list 
    apt-get update 
    
    # install NFS 
    if [ $3 = 'CP' ]; then
      apt-get install nfs-server nfs-common -y 
    elif [ $3 = 'W' ]; then
      apt-get install nfs-common -y 
    fi
    
    # install kubernetes
    # both kubelet and kubectl will install by dependency
    # but aim to latest version. so fixed version by manually
    apt-get install -y kubelet=$1 kubectl=$1 kubeadm=$1 containerd.io=$2
    
    # containerd configure to default and cgroup managed by systemd 
    containerd config default > /etc/containerd/config.toml
    sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
    
    # avoid WARN&ERRO(default endpoints) when crictl run  
    cat <<EOF > /etc/crictl.yaml
    runtime-endpoint: unix:///run/containerd/containerd.sock
    image-endpoint: unix:///run/containerd/containerd.sock
    EOF
    
    # ready to install for k8s 
    systemctl restart containerd ; systemctl enable containerd
    systemctl enable --now kubelet
    ```
    
    - 7번째 줄
        - 추가된 쿠버네티스와 도커 Repository의 패키지를 가져온다.
    - 10~14번째 줄
        - NFS(Network File System)를 노드별 목적에 맞게 구성한다.
        - 공유된 디렉터리를 통해 쿠버네티스 클러스터의 공유 시스템을 구성한다.
    - 19번째 줄
        - 첫 번째 변수(`$1=k8s_V=’1.36.0-1.1’`)로 넘겨받은 1.36.0 버전의 kubectl, kubelet, kubeadm을 설치한다.
        - 두 번째 변수(`$2=ctrd_V=’2.2.3-1~ubuntu.24.04~noble'`)로 넘겨받은 2.2.3 버전의 Containerd를 설치한다.
    - 22~23번째 줄
        - Containerd가 cgroup을 관리할 때 systemd를 사용하도록 한다.
        - 프로세스에 할당하는 CPU, 메모리, 네트워크 대역폭 등과 같은 리소스를 개별적으로 제한하기 위한 시스템 커널의 기능을 cgroup이라고 한다. Containerd는 이 기술을 사용해 컨테이너에 리소스를 할당한다.
    - 26~29번째 줄
        - 컨테이너 관리 도구(crictl)에 Containerd를 사용한다고 설정한다.
        - 다른 도구가 컨테이너 관리 도구로 사용되어 발생하는 에러를 방지한다.
    - 32~33번째 줄
        - Containerd의 변경된 설정 값을 읽어 온 후 시스템에 등록하고 시작한다.
        - kubelet은 변경할 설정 값이 없으므로 바로 시스템에 등록하고 시작한다.
5. `controlplane_node.sh` : 1개의 가상 머신(cp-k8s)을 쿠버네티스 Control Plane으로 구성하는 스크립트
    
    ```bash
    #!/usr/bin/env bash
    
    # init kubernetes (+kubernetes-version: kubeadm defaults to latest stable patch)
    kubeadm init --token 123456.1234567890123456 --token-ttl 0 \
                 --kubernetes-version=v$1 \
                 --pod-network-cidr=172.16.0.0/16 \
                 --apiserver-advertise-address=192.168.1.10
    
    # config for control-plane node only 
    mkdir -p $HOME/.kube
    cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    chown $(id -u):$(id -g) $HOME/.kube/config
    
    # CNI raw address & config for kubernetes's network 
    CNI_ADDR="https://raw.githubusercontent.com/sysnet4admin/IaC/main/k8s/CNI"
    kubectl apply -f $CNI_ADDR/calico-quay-v3.31.2.yaml
    
    # kubectl completion on bash-completion dir
    kubectl completion bash >/etc/bash_completion.d/kubectl
    
    # alias kubectl to k 
    echo 'alias k=kubectl'               >> ~/.bashrc
    echo "alias ka='kubectl apply -f'"   >> ~/.bashrc
    echo "alias kg-po-ip-stat-no='kubectl get pods -o=custom-columns=\
    NAME:.metadata.name,IP:.status.podIP,STATUS:.status.phase,NODE:.spec.nodeName'" \
                                         >> ~/.bashrc 
    echo 'complete -F __start_kubectl k' >> ~/.bashrc
    
    # git clone book source 
    git clone https://github.com/sysnet4admin/_Book_k8sInfra.git 
    mv /home/vagrant/_Book_k8sInfra $HOME
    find $HOME/_Book_k8sInfra -regex ".*\.\(sh\)" -exec chmod 700 {} \;
    
    # make rerepo-book-k8sinfra and input proper permission
    cat <<EOF > /usr/local/bin/rerepo-book-k8sinfra
    #!/usr/bin/env bash
    rm -rf $HOME/_Book_k8sInfra
    git clone https://github.com/sysnet4admin/_Book_k8sInfra.git $HOME/_Book_k8sInfra
    find $HOME/_Book_k8sInfra -regex ".*\.\(sh\)" -exec chmod 700 {} \;
    EOF
    chmod 700 /usr/local/bin/rerepo-book-k8sinfra
    ```
    
    - 4~7번째 줄
        - kubeadm을 통해 쿠버네티스의 워커 노드를 받아들일 준비를 한다.
        - 토큰을 123456.1234567890123456으로 지정하고 TTL을 0으로 설정해 기본 값인 24시간 후에도 토큰이 유지되도록 한다.
        - 쿠버네티스 Control Plane을 버전을 설치한 버전으로 고정한다.
        - 쿠버네티스가 자동으로 컨테이너에 부여하는 네트워크를 172.16.0.0/16으로 제공하고, 워커 노드가 접속하는 API 서버의 IP를 192.168.1.10으로 지정해 워커 노드들이 자동으로 쿠버네티스 API 서버에 연결되게 한다.
    - 10~12번째 줄
        - Control Plane 노드에서 현재 사용자가 쿠버네티스를 정상적으로 구동할 수 있게 설정 파일을 루트의 홈 디렉터리(/root)에 복사하고 쿠버네티스를 이용할 사용자에게 권한을 준다.
    - 15~16번째 줄
        - CNI(컨테이너 네트워크 인터페이스)인 Calico의 설정을 적용해 쿠버네티스의 네트워크를 구성한다.
    - 19번째 줄
        - kubectl 실행 시에 다음 입력 구문을 자동 완성 표시해 주기 위한 참고 파일을 생성한다.
    - 22~27번째 줄
        - kubectl을 좀 더 간단히 실행하기 위해 alias를 k로 설정하고, k에 대해 자동 완성이 수행되도록 한다.
        - 필요 시, ka 또는 kg-po-ip-stat-no처럼 더 설정할 수도 있다.
    - 30~32번째 줄
        - 해당 실습 코드에 대해 실습을 진행할 루트 홈 디렉터리(/root)로 이동한다.
        - Bash 스크립트(.sh)를 find로 찾아서 바로 실행 가능한 상태가 되도록 chmod 700으로 설정한다.
    
6. `worker_nodes.sh` : 3개의  가상 머신(w1-k8s, w2-k8s, w3-k8s)에 쿠버네티스 Worker Node를 구성하는 스크립트
    
    ```bash
    #!/usr/bin/env bash
    
    # config for worker nodes only
    kubeadm join --token 123456.1234567890123456 \
                 --discovery-token-unsafe-skip-ca-verification 192.168.1.10:6443
    ```
    
    - 4~5번째 줄
        - kubeadm을 이용해 쿠버네티스 Control Plane 노드에 접속한다.
        - 연결에 필요한 토큰은 기존에 Control Plane 노드에서 생성한 123456.1234567890123456을 사용한다.
        - 간단한 구성을 위해 --discovery-token-unsafe-skip-ca-verification으로 인증을 무시한다.
        - API 서버 주소인 192.168.1.10으로 기본 포트 번호인 6443 포트에 접속하도록 한다.
    
7. 경로 확인 및 `vagrant up` 명령으로 가상 머신 구성
    
    ```bash
    ## 현재 경로 확인 (Clone한 Repository)
    pwd
    
    ## 파일 목록 확인
    ls -l
    
    ## 가상 머신 구성
    vagrant up
    ```
    
    ![3. 쿠버네티스 구성하기 화면 01](step-01.png)
    
8. 앞서 설정한 Tabby 세션 창 중 cp-k8s 접속
9. `kubectl get nodes` 명령으로 쿠버네티스 클러스터의 Control Plane, Worker Node 정상 확인
    
    ![3. 쿠버네티스 구성하기 화면 02](step-02.png)
    

## 4. 파드 배포 중심으로 쿠버네티스 구성 요소 살펴보기

### 4.1. 설치된 쿠버네티스 구성 요소 확인

쿠버네티스 클러스터를 이루는 구성 요소들은 모두 파드 형태로 이루어져 있다.

```bash
kubectl get pods --all-namespaces
```

![4. 파드 배포 중심으로 쿠버네티스 구성 요소 살펴보기 화면 03](step-03.png)

> [!NOTE] 쿠버네티스 구성 요소의 이름 생성 규칙
> 동시에 여러 개가 존재하는 경우 중복된 이름을 피하려고 뒤에 해시(hash) 코드가 삽입된다. 이때, 해시코드는 무작위 문자열로 생성된다.
>
> 이름을 직접 지정할 수는 있지만, 언제라도 문제가 발견되면 다시 생성되는 특성을 가지는 파드로 이루어지기 때문에 자동으로 지정되도록(무작위로) 하는 것이 쉽다.

### 4.2. 관리자가 파드를 배포할 때

#### 4.2.1. 컨트롤 플레인 노드

1. kubectl
    - 쿠버네티스 클러스터에 명령을 내리는 역할을 한다.
    - 다른 구성 요소들과 다르게 바로 실행되는 명령어 형태인 바이너리(binary)로 배포된다.
    - API 서버와 주로 통신하며, 여기서는 Control Plane에 구성한다. (Control Plane 노드에 있을 필요는 없음)
2. API 서버
    - 쿠버네티스 클러스터의 중심 역할을 하는 통로이다.
    - 주로 상태 값을 저장하는 etcd와 통신하지만, 그 밖의 요소들 또한 API 서버를 중심에 두고 통신한다.
3. etcd
    - 구성 요소들의 상태 값이 모두 저장되는 곳으로, etcd 외의 다른 구성 요소는 상태 값을 관리하지 않는다.
    - etcd의 정보만 백업되어 있다면, 긴급한 장애 상황에 쿠버네티스 클러스터는 복구할 수 있다.
    - etcd는 분산 저장이 가능한 key-value 저장소이므로, 복제해 여러 곳에 저장해 두면 하나의 etcd에서 장애가 나더라도 가용성을 확보할 수 있다.
4. 컨트롤러 매니저
    - 쿠버네티스 클러스터의 오브젝트 상태를 관리한다.
    - 예를 들어, Worker Node에서 통신이 되지 않는 경우 상태 체크와 복구는 컨트롤러 매니저에 속한 노드 컨트롤러에서 이루어진다.
    - 다른 예로, ReplicaSet Controller는 ReplicaSet에 요청받은 파드 수대로 파드를 생성한다.  
    → 다양한 상태 값을 관리하는 주체들이 컨트롤러 매니저에 소속되어 각자 역할을 수행한다.
5. 스케줄러
    - 노드의 상태와 리소스, 레이블, 요구 조건 등을 고려해 파드를 어떤 워커 노드에 생성할 것인지를 결정하고 할당한다.
    - 파드를 조건에 맞는 Worker Node에 지정하고, 파드가 Worker Node에 할당되는 일정을 관리하는 역할을 담당한다.

#### 4.2.2. 워커 노드

1. kubelet
    - 파드의 구성 내용(PodSpec)을 받아 컨테이너 런타임으로 전달하고, 파드 안의 컨테이너들이 정상적으로 동작하는지 모니터링한다.
2. 컨테이너 런타임(CRI, Container Runtime Interface)
    - 파드를 이루는 컨테이너의 실행을 담당한다.
    - 파드 안에서 다양한 종류의 컨테이너가 문제없이 작동하게 하는 표준 인터페이스이다.
3. 파드
    - 1개 이상의 컨테이너로 구성되어 단일 목적을 수행하기 위한 단위이다.
    - 파드는 언제라도 죽을 수 있다는 특징을 가지고 있다.

#### 4.2.3. 선택 가능한 구성 요소

1. 네트워크 플러그인
    - 쿠버네티스 클러스터의 통신을 위해 네트워크 플러그인을 선택하고 구성해야 한다.
    - 네트워크 플러그인은 일반적으로 CNI로 구성하며, Calico, Cilium, Flannel, kube-router가 있다.  
    (여기서는 Calico를 사용)
2. CoreDNS
    - 빠르고 유연한 DNS 서버로, 클라우드 네이티브 컴퓨팅 재단에서 보증하는 프로젝트이다.
    - 쿠버네티스 클러스터에서 도메인 이름을 이용해 통신하는 데 사용한다.
    - IP 보다 도메인 이름을 편리하게 관리해 주는 CoreDNS를 사용하는 것이 일반적이다.

> [!NOTE] CNI (Container Network Interface)
> - 컨테이너의 네트워크 안정성과 확장성을 보장하기 위해 개발되었다.
> - CNI에 사용할 수 있는 네트워크 플러그인은 다양하며, 구성 방식과 지원하는 기능, 성능이 각기 다르므로 사용 목적에 선택하면 된다.
> - 예를 들어, Calico는 L3로 컨테이너 네트워크를 구성하고, Flannel은 L2로 컨테이너 네트워크를 구성한다.
> - 네트워크 프로토콜인 BGP와 VXLAN의 지원, ACL 지원, 보안 기능 제공 등을 고려하여 선택할 수 있어 설계 유연성이 높다.

### 4.3. 사용자가 배포된 파드에 접속할 때

1. kube-proxy
    - 쿠버네티스 클러스터는 파드가 위치한 노드에 kube-proxy를 통해 파드가 통신할 수 있는 네트워크를 설정한다.
    - 실제 통신은 br_netfilter와 iptables로 관리한다.
2. Pod
    - 이미 배포된 파드에 접속하고 필요한 내용을 전달 받는다.
    - 대부분의 사용자는 파드가 어느 Worker Node에 위치하는지 신경쓰지 않아도 된다.

## 5. 파드의 생명주기로 쿠버네티스 구성 요소 살펴보기

### 5.1. 파드의 생명주기(Lifecycle)

쿠버네티스의 가장 큰 장점은 쿠버네티스의 구성 요소마다 하는 일이 명확하게 구분되어 있어 각자의 역할만 수행하면 클러스터 시스템이 안정적으로 운영된다는 점이다. 이는 마이크로서비스 아키텍처(MSA) 구조와도 밀접하게 연관된다.

또한 역할이 나뉘어 있어 문제가 발생했을 때 디버깅하기도 쉽다.

생명주기(Lifecycle)는 파드가 생성, 수집, 삭제되는 과정을 나타낸다.

![5. 파드의 생명주기로 쿠버네티스 구성 요소 살펴보기 화면 04](step-04.png)

1. kubectl을 통해 API 서버에 파드 생성을 요청한다.
2. (업데이트가 있을 때마다 매번) API 서버에 전달된 내용이 있으면 API 서버는 etcd에 전달된 내용을 모두 기록해 클러스터의 상태 값을 최신으로 유지한다.  
→ 쿠버네티스 클러스터의 각 요소가 상태를 업데이트할 때마다 모두 API 서버를 통해 etcd에 기록된다.
3. API 서버에 파드 생성이 요청된 것을 컨트롤러 매니저가 인지하면 컨트롤러 매니저는 파드를 생성하고, 이 상태를 API 서버에 전달한다.  
(아직 어떤 Worker Node에 배치할지 정한 상태는 아니다.)
4. API 서버에 파드가 생성되었다는 정보를 스케줄러가 인지한다. 생성된 파드를 어떤 Worker Node에 배치할지 조건을 고려해 결정하고 해당 Worker Node에 파드를 띄우도록 요청한다.
5. API 서버에 전달된 정보대로 지정한 Worker Node에 파드가 속해있는지 스케줄러가 kubelet으로 확인한다.
6. kubelet에서 컨테이너 런타임으로 파드 생성을 요청한다.
7. 파드가 생성된다.
8. 파드가 사용 가능한 상태가 된다.

### 5.2. 쿠버네티스의 선언적 시스템 구조

쿠버네티스는 **선언적(Declarative) 시스템 구조**를 기반으로 동작한다. 사용자가 추구하는 상태를 선언하면, 쿠버네티스는 현재 상태를 지속적으로 확인하고 선언된 상태와 일치하도록 조정한다.

- 선언적 방식과 명령형 방식
    
    
    | 구분 | 명령형(Imperative) | 선언적(Declarative) |
    | --- | --- | --- |
    | 지시 방식 | 작업의 수행 방법을 지시 | 원하는 최종 상태를 선언 |
    | 동작 방식 | 명령을 순차적으로 수행 | 상태를 비교하고 조정 |
    | 예시 | 파드를 3개 생성해라 | 파드를 3개로 유지해라 |
- 선언적 시스템의 동작 원리
    - Desired State(추구하는 상태): 사용자가 원하는 클러스터의 상태
    - Current State(현재 상태): 현재 관측된 클러스터의 상태
    - Reconciliation(상태 조정): 현재 상태를 추구하는 상태와 일치시키는 과정

- 선언적 시스템의 동작 순서
    1. 사용자가 API 서버에 추구하는 상태를 선언한다.
    2. API 서버는 상태 정보를 etcd에 저장한다.
    3. 각 구성 요소는 API 서버를 통해 상태 정보를 확인한다.
    4. 추구하는 상태와 현재 상태를 비교한다.
    5. 두 상태가 일치하도록 지속적으로 조정한다.
    
    예를 들어 파드 3개를 유지하도록 선언한 상태에서 파드 1개가 삭제되면, 컨트롤러는 부족한 파드 1개를 생성하여 원하는 상태를 유지한다.
    

### 5.3. Control Plane과 Worker Node의 동작 방식

| 구분 | Control Plane | Worker Node |
| --- | --- | --- |
| 주요 역할 | 클러스터의 상태 관리 | 실제 파드 및 컨테이너 실행 |
| 동작 방식 | 선언적 상태 관리 | 선언적 상태 관리 및 절차적 명령 수행 |
| 주요 구성 요소 | API 서버, etcd, 컨트롤러 매니저, 스케줄러 | kubelet, 컨테이너 런타임 |
- Control Plane은 클러스터 전체가 추구하는 상태를 유지하도록 관리한다.
- Worker Node는 kubelet과 컨테이너 런타임을 통해 컨테이너의 생성, 실행, 종료 등의 실제 작업을 수행한다.

> [!NOTE]
> Worker Node의 kubelet 역시 선언적 상태 조정 방식을 사용한다.  
> 다만 컨테이너를 실제로 생성하고 제거하는 과정에서는 명령형 방식으로 수행한다.

### 5.4. 선언적 시스템의 장점

- 장애 발생 시 자동 복구(Self-Healing)
- 클러스터 상태의 일관성 유지
- 지속적인 상태 감시 및 조정
- 시스템의 안정성 향상

## 6. 쿠버네티스 구성 요소의 기능 검증하기

### 6.1. kubelet

kubelet은 쿠버네티스에서 파드의 생성과 상태 관리 및 복구 등을 담당하는 매우 중요한 구성 요소이다. 따라서 kubelet에 문제가 생기면 파드가 정상적으로 관리되지 않는다.

1. nginx 웹 서버 파드 배포한다.
    
    ```bash
    kubectl run po-nginx --image=nginx
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 05](step-05.png)
    
2. 파드 상태(정상)를 확인한다.
    
    ```bash
    kubectl get pods
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 06](step-06.png)
    
3. 파드가 배포된 Worker Node를 확인한다.
    
    ```bash
    kubectl get pods -o wide
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 07](step-07.png)
    
4. 배포된 Worker Node에 접속해 kubelet 서비스 중지한다. (문제 상황 유발)
    
    ```bash
    ## 배포된 Worker Node 확인
    hostname
    
    ## kubelet 중지
    systemctl stop kubelet
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 08](step-08.png)
    
5. Control Plane에서 파드 상태 확인 및 파드를 삭제한다. (명령 수행)
    
    ```bash
    kubectl get pod
    
    kubectl delete pod po-nginx
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 09](step-09.png)
    
6. Ctrl + C로 중지 후 상태를 재확인한다.
    
    → Terminating 상태이며  kubelet이 작동하지 않는 상태로 파드가 삭제되지 않는다.
    
    ```bash
    Ctrl+C
    
    kubectl get pods
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 10](step-10.png)
    
7. Worker Node의 kubelet을 다시 시작한다. (복구)
    
    ```bash
    systemctl start kubelet
    
    systemctl status kubelet
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 11](step-11.png)
    
8. Control Plane 내 정상 삭제를 확인한다.
    
    ```bash
    kubectl get pods
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 12](step-12.png)
    

> [!NOTE]
> kubelet에 문제가 생기면 파드가 제대로 관리되지 않는다.

### 6.2. kube-proxy

kubelet이 파드의 상태를 관리한다면 kube-proxy는 파드의 통신을 담당한다.

1. Control Plane 노드인 cp-k8s에서 kubectl run을 이용해 nginx 파드를 배포한다.
    
    ```bash
    kubectl run po-nginx --image=nginx
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 13](step-13.png)
    
2. 배포된 파드의 IP와 Worker Node를 확인한다.
    
    ```bash
    kubectl get pods -o wide
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 14](step-14.png)
    
3. curl로 전 단계에서 확인한 파드의 IP를 이용해 nginx 웹 서버 메인 페이지 내용을 확인한다.
    
    ```bash
    curl <Pod's IP>
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 15](step-15.png)
    
4. 배포된 Worker Node 접속 후 IP 패킷 포워딩 기능을 해제한다. (kube-proxy에 문제가 발생한 상황과 유사한 상황)
    
    ```bash
    hostname
    
    echo 0 > /proc/sys/net/ipv4/ip_forward
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 16](step-16.png)
    
5. Control Plane(cp-k8s)에서 다시 한 번 curl로 nginx 웹 서버 페이지를 받아온다.
    
    파드의 위치와 상태 모두 정상(Running)이지만, kube-proxy가 이용하는 IP 패킷 포워딩에 문제가 있어서 파드의 nginx 웹 서버와의 통신이 실패한다. (timeout)
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 17](step-17.png)
    
6. 다시 IP 패킷 포워딩이 정상적으로 이루어지도록 Worker Node에서 아래 명령을 수행한다.
    
    ```bash
    hostname
    
    echo 1 > /proc/sys/net/ipv4/ip_forward
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 18](step-18.png)
    
7. Control Plane(cp-k8s)에서 다시 curl 명령으로 정보를 정상적으로 받아 오는지 확인한다.
    
    ```bash
    curl <Pod's IP>
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 19](step-19.png)
    

### 6.3. API 서버

API 서버는 kubectl 등을 통해 쿠버네티스 클러스터의 모든 요청이 시작되는 지점이다. 따라서 API 서버에 문제가 생기면 모든 쿠버네티스 요소에 요청한 내용이 전달되기 어렵다.

1. API 서버에 문제가 없는지 현재 상태를 확인한다.
    
    ```bash
    kubectl get pods -A | grep api
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 20](step-20.png)
    
2. 아래 스크립트 파일(unload_kube_apiserver.sh)을 통해 api 서버가 내려가도록 한다.
    
    ```bash
    #!/usr/bin/env bash
    
    # unload k8s API-Server 
    cp /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/kube-apiserver-backup.yaml 
    mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/kube-apiserver.yaml 
    echo "Unloaded kube-apiserver"
    ```
    
    ```bash
    ~/_Book_k8sInfra/ch3/3.1.6/unload_kube_apiserver.sh
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 21](step-21.png)
    
    > [!NOTE] Static Pod
    > - API 서버의 도움 없이 직접 노드에 있는 kubelet에서 관리하는 파드를 스태틱 파드라고 한다.
    > - Control Plane에 해당하는 대부분의 파드 또한 아직 API 서버가 동작하기 전에 기동되어야 하기 때문에 Static Pod로 구성되어 있다.
    > - Static Pod를 구성하는 파일들의 기본 위치는 **/etc/kubernetes/manifests**이다.
    > - 위 스크립트는 Static Pod 설정 파일(/etc/kubernetes/manifests/kube-apiserver.yaml)을 /tmp/kube-apiserver.yaml로 옮겨서 API 서버가 동작하지 않도록 한다.
    
3. API 서버를 다시 확인한다.
    
    → API 서버가 조회되지 않으며, 배포된 nginx 파드조차 조회되지 않는 쿠버네티스 클러스터에 완전히 접근할 수 없는 상태임을 확인한다.
    
    ```bash
    kubectl get pods -A | grep api
    
    kubectl get pods
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 22](step-22.png)
    
4. 아래 스크립트 파일(load_kube_apiserver.sh)을 실행해 API 서버를 다시 기동한다.
    
    1분 후에도 제대로 동작하지 않는다면, /etc/kubernetes/manifest 디렉터리에 kube-apiserver.yaml 파일을 우선 확인한다.  
    (없다면, `cp /tmp/kube-apiserver-backup.yaml /etc/kubernetes/manifests/kube-apiserver.yaml` 명령 수행 후 1분 뒤 정상 여부를 확인한다.)
    
    ```bash
    #!/usr/bin/env bash
    
    # load k8s API-Server 
    mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml 
    echo "Loading kube-apiserver"
    echo "Wait for 1 minute!!!"
    ```
    
    ```bash
    ~/_Book_k8sInfra/ch3/3.1.6/res/load_kube_apiserver.sh
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 23](step-23.png)
    
5. 쿠버네티스 클러스터에 정상적으로 접속되는지 확인하기 위해 배포된 nginx 파드와 API 서버의 상태를 확인한다.
    
    ```bash
    kubectl get pods
    
    kubectl get pods -A | grep api
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 24](step-24.png)
    
6. 테스트한 nginx 파드를 삭제한다.
    
    ```bash
    kubectl delete pod po-nginx
    ```
    
    ![6. 쿠버네티스 구성 요소의 기능 검증하기 화면 25](step-25.png)
    

## 7. 쿠버네티스 기본 오브젝트

쿠버네티스를 사용하는 관점에서 파드는 <strong>명세(spec)</strong>와 **상태(status)** 등의 값을 가지고 있다. 이런 값을 가지고 있는 파드의 개별 속성을 포함해 부르는 단위를 <strong>오브젝트(Object)</strong>라고 한다.

가장 기초가 되는 오브젝트는 다음과 같다.

1. 네임스페이스(Namespace)
    - 쿠버네티스 클러스터에서 사용되는 리소스들을 구분해 관리하는 그룹이다.
    - 예를 들어, 기본 할당 default, 쿠버네티스 시스템에서 사용되는 kube-system, 온프레미스에서 쿠버네티스를 사용할 경우 외부에서 쿠버네티스 접속을 위한 metallb-system 등이 있다.
2. 파드(Pod)
    - 쿠버네티스에서 실행되는 최소 단위로, 독립적인 공간과 사용 가능한 IP를 가지고 있다.
    - 하나의 파드는 1개 이상의 컨테이너를 가지고 있기 때문에 여러 기능을 묶어 하나의 목적으로 사용할 수도 있다.
    - 범용으로 사용할 때에는 대부분 1개의 파드에 한 종류의 컨테이너를 적용한다.
3. 서비스(Service)
    - 파드는 클러스터 내에서 유동적이기 때문에 접속 정보가 고정적일 수 없다. 따라서 파드 접속을 안정적으로 유지하도록 서비스를 통해 내외부로 연결된다.
    - 서비스는 새로 파드가 생성될 때 부여되는 새로운 IP를 기존에 제공하던 기능과 연결한다.  
    (쿠버네티스 외부에서 쿠버네티스 내부로 접속할 때 내부가 어떤 구조로 되어 있는지, 파드가 살았는지 죽었는지 신경쓰지 않아도 이를 논리적으로 연결해 준다.)
    - 기존 인프라의 로드밸런서, 게이트웨이와 비슷한 역할을 한다.
4. 볼륨(Volume)
    - 파드가 생성될 때 파드에서 사용할 수 있는 디렉터리를 제공한다.
    - 기본적으로 파드는 영속적인 개념이 아니라 제공되는 디렉터리도 임시로 사용한다.
    - 볼륨 오브젝트를 통해 파드가 사라지더라도 저장과 보존이 가능한 디렉터리 구성이 가능하다.
5. 그외
    - 설정을 담당하는 컨피그맵(ConfigMap), 시크릿(Secret) 등이 있다.

## 8. 쿠버네티스 오브젝트 생성 방법

kubectl을 통해 쿠버네티스 오브젝트를 생성하는 명령은 총 3개이다.

### 8.1. kubectl run

단일 파드를 간단하게 생성할 때 사용된다.

### 8.2. kubectl create

run 명령과 같이 명령어로도 사용할 수 있지만, 파일을 읽어 들여서 오브젝트를 생성할 수도 있다.

run과 다르게 다양한 오브젝트를 생성하고 이와 동시에 오브젝트에 필요한 다양한 옵션도 함께 사용할 수 있다.

- 명령을 통한 Deployment 배포
    
    ```bash
    ## 명령어를 통한 Deployment 배포
    kubectl create deployment deploy-nginx --image=nginx --replicas=3
    
    ## 생성된 파드 확인
    kubectl get pods
    
    ## 명령어를 통한 Deployment 삭제
    kubectl delete deployment deploy-nginx
    ```
    
    ![8. 쿠버네티스 오브젝트 생성 방법 화면 26](step-26.png)
    
- 파일(YAML)을 통한 Deployment 배포
    
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: deploy-nginx
      name: deploy-nginx
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: deploy-nginx
      template:
        metadata:
          labels:
            app: deploy-nginx
        spec:
          containers:
          - image: nginx
            name: nginx
    ```
    
    ```bash
    ## YAML 파일 내용 확인
    cat deploy-nginx.yaml
    
    ## -f 옵션을 통한 Deployment 배포
    kubectl create -f deploy-nginx.yaml
    
    ## 생성된 파드 확인
    kubectl get pods
    
    ## -f 옵션을 통한 Deployment 삭제
    kubectl delete -f deploy-nginx.yaml
    ```
    
    ![8. 쿠버네티스 오브젝트 생성 방법 화면 27](step-27.png)
    

### 8.3. kubectl apply

create와 같이 구성된 파일을 통해서 쿠버네티스 클러스터에 오브젝트를 생성한다. 그래서 파일을 읽어들이기 위해 -f 옵션을 사용한다. apply와 create는 동일한 결과로 Deployment 배포가 가능하다.

다만, 아래의 차이가 있다.

- apply : 쿠버네티스 클러스터에 적용되어 이를 보고 상태 값을 맞추어 나간다. (선언적 형태)
- create : 생성을 그대로 요청한다. (명령적 형태)
