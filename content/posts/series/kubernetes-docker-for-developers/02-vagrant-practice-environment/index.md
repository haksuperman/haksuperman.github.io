---
title: 베이그런트로 실습 환경 구축하기
linkTitle: 1.2. 베이그런트로 실습 환경 구축하기
date: '2026-12-22T20:32:18+09:00'
draft: false
collection: series
seriesId: kubernetes-docker-for-developers
seriesOrder: 20
tags:
- Kubernetes
- Vagrant
- VirtualBox
- Ubuntu
---

## 1. 가상 머신에 필요한 설정 자동으로 구성하기

Vagrantfile을 새롭게 작성하여 원하는 구성으로 가상 머신을 생성할 수 있다.

Vagrant는 루비(Ruby)라는 언어로 작성한다.

### 1.1. 코드 입력

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :
Vagrant.configure("2") do |config| 
  config.vm.define "cp-k8s" do |cfg|
    cfg.vm.box = "sysnet4admin/Ubuntu-k8s"
    cfg.vm.box_url = "https://box.kuberneteslab.dev/sysnet4admin/Ubuntu-k8s"
    cfg.vm.provider "virtualbox" do |vb|
      vb.name = "cp-k8s(github_SysNet4Admin)"
      vb.cpus = 2
      vb.memory = 4096
      vb.customize ["modifyvm", :id, "--groups", "/k8s-SM(github_SysNet4Admin)"]
    end
    cfg.vm.host_name = "cp-k8s"
    cfg.vm.network "private_network", ip: "192.168.1.10"
    cfg.vm.network "forwarded_port", guest: 22, host: 60010, auto_correct: true, id: "ssh"
    cfg.vm.synced_folder "../data", "/vagrant", disabled: true
  end
end
```

- 1~2번째 줄 : 현재 파일이 루비(Ruby)임을 인식하게 하는 호환 코드이며, 아무런 영향을 끼치지 않는다.
- 3번째 줄 : “2”는 베이그런트에서 루비로 코드를 읽어 들여 실행할 때 작동하는 API 버전이고, 뒤의 `do |config|`는 베이그런트 설정의 시작을 알린다.
- 4번째 줄 : 가상 머신을 “cp-k8s”로 정의하고, `do |cfg|`를 추가해 원하는 설정으로 변경한다. 이렇게 `do |이름|`으로 시작한 작업은 end로 종료한다.
- 5번째 줄 : 기본 값 `config.vm.box`를 `do |cfg|`에 적용한 내용을 받아 `cfg.vm.box`로 변경한다.
- 6번째 줄 : `config.vm.box_url`도 같은 방식으로 `cfg.vm.box_url`로 변경한다.
- 7번째 줄 : 베이그런트의 프로바이더가 VirtualBox라는 것을 정의한다.  
(프로바이더는 베이그런트를 통해 제공되는 코드가 실제로 가상 머신으로 배포될 수 있도록 해 주는 소프트웨어)
    
    다음으로 VirtualBox에서 필요한 설정을 정의하는데, 그 시작을 `do |vb|`로 정의한다.
    
- 8~12번째 줄 : VirtualBox에서 생성한 가상 머신의 이름, CPU 수, 메모리 크기, 소속된 그룹을 명시한다. end를 적어 VirtualBox 설정이 끝났음을 알린다.
- 13번째 줄 : 가상 머신에 대한 설정으로, `do |cfg|`에 속한 작업이다. 호스트의 이름(cp-k8s)을 설정한다.
- 14번째 줄 : 호스트 전용 네트워크를 private_network로 설정해 eth1의 인터페이스를 호스트 전용(Host-only)으로 구성하고 IP는 192.168.1.10으로 지정한다.
- 15번째 줄 : ssh 통신은 호스트 60010번을 게스트 22번으로 전달하도록 구성한다. 포트 중복을 방지하기 위해 `auto_correct: true`로 설정한다.
- 16번째 줄 : 호스트(PC 또는 노트북)와 게스트(가상 머신) 사이에 디렉터리 동기화가 이루어지지 않게 설정(`disabled: true`)한다.
- 17~18번째 줄 : 설정 작업(`do |config|`, `do |cfg|`)이 종료되었음을 end 구문으로 명시한다.

> [!NOTE] `id: "ssh"` 설정이 필요한 이유
> 베이그런트에서는 ssh 서비스의 기본 포트 번호인 22번을 `id: "ssh"`로 설정하지 않으면 다음과 같이 중복된 2개의 포트로 설정한다.
>
> - 127.0.0.1:2222 → 22
> - 127.0.0.1:60010 → 22
>
> 이러한 낭비를 줄이기 위해 `id: "ssh"`로 설정해 하나의 포트만 사용하도록 한다.

### 1.2. 코드 실행

1. 위에서 작성한 Vagrantfile이 있는 위치에서 `vagrant up` 명령을 실행한다.
    
    ![1. 가상 머신에 필요한 설정 자동으로 구성하기 화면 01](step-01.png)
    
    > [!CAUTION] vagrant up 실패: vmnet_start_interface returned 1001 (VERR_INVALID_PARAMETER)
    > - **환경:** Mac mini (Apple Silicon), VirtualBox 7.2.8, Vagrant 2.4.9
    > - **원인:** Vagrant가 host-only 네트워크를 만들 때 LowerIP와 UpperIP를 모두 `.0` 주소로 설정함. 이 Mac에서는 그 범위로 VM 네트워크 연결이 실패함. Vagrantfile이나 직접 바꾼 설정의 문제는 아님.
    > - **해결**
    >     1. 네트워크 이름과 범위 확인  
    >     `VBoxManage list hostonlynets`
    >     2. 주소 범위 수정 (이름과 IP 대역은 1번 결과에 맞게 변경)  
    >     `VBoxManage hostonlynet modify --name=vagrantnet-vbox1 --lower-ip=192.168.1.1 --upper-ip=192.168.1.254 --netmask=255.255.255.0`
    >     3. 다시 실행  
    >     `vagrant up`
    > - **참고**
    >     - vagrant destroy 후에는 네트워크가 다시 만들어질 수 있으므로, 같은 오류가 나면 1~3번 반복
    >     - [https://haksuperman.github.io/posts/vagrant-up-verr-invalid-parameter/](https://haksuperman.github.io/posts/vagrant-up-verr-invalid-parameter/)
    
2. `vagrant ssh` 명령으로 생성된 우분투 리눅스에 접속한다.
    
    ![1. 가상 머신에 필요한 설정 자동으로 구성하기 화면 02](step-02.png)
    
3. IP가 정상적으로 설정되었는지 확인한다.
    
    ![1. 가상 머신에 필요한 설정 자동으로 구성하기 화면 03](step-03.png)
    
4. exit를 실행해 우분투 접속을 종료한다.
    
    ![1. 가상 머신에 필요한 설정 자동으로 구성하기 화면 04](step-04.png)
    

## 2. 가상 머신에 추가 패키지 설치하기

우분투의 패키지 리스트를 업데이트하고 필요한 패키지를 설치하는 것을 다룬다.

### 2.1. 코드 입력

Vagrantfile에 셸(shell) 프로비전(provision)을 추가한다.

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :
Vagrant.configure("2") do |config| 
  config.vm.define "cp-k8s" do |cfg|
    cfg.vm.box = "sysnet4admin/Ubuntu-k8s"
    cfg.vm.box_url = "https://box.kuberneteslab.dev/sysnet4admin/Ubuntu-k8s"
    cfg.vm.provider "virtualbox" do |vb|
      vb.name = "cp-k8s(github_SysNet4Admin)"
      vb.cpus = 2
      vb.memory = 4096
      vb.customize ["modifyvm", :id, "--groups", "/k8s-SM(github_SysNet4Admin)"]
    end
    cfg.vm.host_name = "cp-k8s"
    cfg.vm.network "private_network", ip: "192.168.1.10"
    cfg.vm.network "forwarded_port", guest: 22, host: 60010, auto_correct: true, id: "ssh"
    cfg.vm.synced_folder "../data", "/vagrant", disabled: true   
    cfg.vm.provision "shell", path: "update_n_install_pkg.sh" #add provisioning script
  end
end
```

- 17번째 줄 : vm.provision “shell” 구문으로 경로(path)에 있는 update_n_install_pkg.sh를 게스트(우분투) 내부에서 호출해 실행되도록 한다.

Vagrantfile이 위치한 디렉터리에서 추가 패키지를 설치하기 위한 스크립트를 다음과 같이 작성하고 update_n_install_pkg.sh라는 이름으로 저장한다.

```bash
#!/usr/bin/env bash

# update package list 
apt-get update 
# install lsb-release
apt-get install -y lsb-release 

```

Vagrantfile에서 호출한 update_n_install_pkg.sh로 입력해 둔 배시셸 파일을 실행해 우분투의 패키지를 최신으로 업데이트하고, 그중 배포판 버전과 코드명을 확인할 수 있도록 도와주는 lsb-release를 설치한다.

### 2.2. 코드 실행

1. 터미널에서 `vagrant provision` 명령으로 추가한 프로비전 구문을 실행한다.  
(`cfg.vm.provision "shell", path: "update_n_install_pkg.sh" #add provisioning script`)
    
    ![2. 가상 머신에 추가 패키지 설치하기 화면 01](step-05.png)
    
2. `vagrant ssh` 명령을 실행해 우분투에 접속한다.
    
    ![2. 가상 머신에 추가 패키지 설치하기 화면 02](step-06.png)
    
3. `/etc/os-release` 파일을 확인해 배포판 이름(NAME), 버전 번호(VERSION_ID), 코드 이름(VERSION_CODENAME)을 확인한다.
    
    ![2. 가상 머신에 추가 패키지 설치하기 화면 03](step-07.png)
    
4. `exit` 명령으로 우분투 접속을 종료하고, `vagrant destroy -f` 명령으로 생성한 가상 머신을 삭제한다.
    
    ![2. 가상 머신에 추가 패키지 설치하기 화면 04](step-08.png)
    

## 3. 가상 머신 추가로 구성하기

### 3.1. 코드 입력

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config| 
  config.vm.define "cp-k8s" do |cfg|
    cfg.vm.box = "sysnet4admin/Ubuntu-k8s"
    cfg.vm.box_url = "https://box.kuberneteslab.dev/sysnet4admin/Ubuntu-k8s"
    cfg.vm.provider "virtualbox" do |vb|
      vb.name = "cp-k8s(github_SysNet4Admin)"
      vb.cpus = 2
      vb.memory = 4096
      vb.customize ["modifyvm", :id, "--groups", "/k8s-SM(github_SysNet4Admin)"]
    end
    cfg.vm.host_name = "cp-k8s"
    cfg.vm.network "private_network", ip: "192.168.1.10"
    cfg.vm.network "forwarded_port", guest: 22, host: 60010, auto_correct: true, id: "ssh"
    cfg.vm.synced_folder "../data", "/vagrant", disabled: true   
    cfg.vm.provision "shell", path: "update_n_install_pkg.sh"
    cfg.vm.provision "file", source: "ping_2_nds.sh", destination: "ping_2_nds.sh"
    cfg.vm.provision "shell", path: "config.sh"
  end
  
  #=============#
  # Added Nodes #
  #=============#

  (1..3).each do |i|
    config.vm.define "w#{i}-k8s" do |cfg|
      cfg.vm.box = "sysnet4admin/Ubuntu-k8s"
      cfg.vm.box_url = "https://box.kuberneteslab.dev/sysnet4admin/Ubuntu-k8s"
      cfg.vm.provider "virtualbox" do |vb|
        vb.name = "w#{i}-k8s(github_SysNet4Admin)"
        vb.cpus = 1
        vb.memory = 2048
        vb.customize ["modifyvm", :id, "--groups", "/k8s-SM(github_SysNet4Admin)"]
      end
      cfg.vm.host_name = "w#{i}-k8s"
      cfg.vm.network "private_network", ip: "192.168.1.10#{i}"
      cfg.vm.network "forwarded_port", guest: 22, host: "6010#{i}",auto_correct: true, id: "ssh"
      cfg.vm.synced_folder "../data", "/vagrant", disabled: true
      cfg.vm.provision "shell", path: "update_n_install_pkg.sh"
    end
  end
end
```

- 19번째 줄 : 파일을 게스트 운영 체제에 전달하기 위해 “shell”이 아닌 “file” 구문으로 변경한다. 호스트에 있는 `ping_2_nds.sh` 파일을 게스트의 홈 디렉터리(/home/vagrant)로 전달한다.
- 20번째 줄 : `config.sh`를 게스트에서 실행한다.
- 27~44번째 줄 : 추가로 구성한 3대의 우분투에 대한 구성이다. 3대를 효율적으로 구성하기 위해 반복문을 사용한다. 반복은 `(1..3).each`로 이루어지며, 해당 값은 `|i|`를 통해 `#{i}`로 치환되어 사용된다.

패키지 리스트를 업데이트하고 추가 패키지를 설치하는 스크립트를 작성한다. (`update_n_install_pkg.sh`)

```bash
#!/usr/bin/env bash

# update package list 
apt-get update 
# install lsb-release
apt-get install -y lsb-release 
```

ping 테스트 파일을 작성한다. (`ping_2_nds.sh`)

```bash
# ping 1 time per node
ping 192.168.1.101 -c 1
ping 192.168.1.102 -c 1
ping 192.168.1.103 -c 1
```

추가로 설치한 우분투 3대로 ping을 통해 네트워크 정상 작동 여부를 확인한다. (`config.sh`)

→ ping 테스트 파일(ping_2_nds.sh)이 업로드되고 난 후 실행할 수 있도록 권한을 부여한다. (744)

```bash
#!/usr/bin/env bash
# modify permission  
chmod 744 ./ping_2_nds.sh
```

### 3.2. 코드 실행

4대의 가상 머신을 구성한다. 위에서 작성한 파일들을 Vagrantfile과 동일한 위치에 저장한다.

1. `vagrant up` 명령을 실행해 총 4대의 우분투를 설치하고 구성한다.
    
    ![3. 가상 머신 추가로 구성하기 화면 01](step-09.png)
    
2. `vagrant ssh cp-k8s` 명령으로 설치된 우분투에 접속한다.  
(여러 대의 가상 머신 중 cp-k8s를 지정하여 접속한다.)
    
    ![3. 가상 머신 추가로 구성하기 화면 02](step-10.png)
    
3. 업로드된 ping_2_nds.sh 파일을 실행해 3대의 우분투(192.168.1.101~.103)와 통신 정상을 확인한다.
    
    ![3. 가상 머신 추가로 구성하기 화면 03](step-11.png)
    
4. `exit`로 우분투 접속을 종료한다.
    
    ![3. 가상 머신 추가로 구성하기 화면 04](step-12.png)
