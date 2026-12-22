---
title: 테스트 환경을 자동으로 구성하는 도구
linkTitle: 1.1. 테스트 환경을 자동으로 구성하는 도구
date: '2026-12-22T20:24:37+09:00'
draft: false
collection: series
seriesId: kubernetes-docker-for-developers
seriesOrder: 10
tags:
- Kubernetes
- Docker
- VirtualBox
- Vagrant
- macOS
---

## 1. 개요

코드형 인프라를 통해 인프라 환경을 일정하게 유지하고 구성한다.

코드형 인프라(IaC, Infrastructure as a Code)란 코드로 하드웨어를 설정하고, 운영체제를 설치하고, 네트워크를 구성하고, 개발 환경을 구축하는 것이다.  
즉, 코드로 인프라를 소프트웨어처럼 다룰 수 있다.

이렇게 설치된 환경은 사용자가 모두 동일한 환경에서 테스트를 진행할 수 있고, 문제가 발생했을 때 몇 번의 명령 실행만으로 환경을 다시 새것처럼 구성할 수 있다는 장점이 있다.

여기서는 호스트 시스템에서 빠르고 손쉽게 소프트웨어를 설치하기 위해 명령어 기반으로 진행할 것이며, 윈도우는 `winget` 그리고 macOS에서는 `homebrew`를 사용할 것이다.

실습의 일관성을 위해 도구 버전을 고정하며, 이를 위해 저장소에 포함된 rb 파일로 직접 설치한다. 하지만 homebrew는 기본적으로 이렇게 로컬 rb 파일을 직접 설치하는 것을 제한한다.

따라서, `export HOMEBREW_DEVELOPER=1`명령으로 개발자 모드를 켜야 한다.

> [!NOTE] 코드형 인프라(IaC, Infrastructure as a Code)
> 기존에 사람이 수작업으로 생성하던 인프라를 코드로 작성해 실행하기 때문에 항상 일정하고 안정적인 결과를 얻을 수 있다.  
> 코드형 인프라 사용을 통해 다음과 같은 장점을 얻을 수 있다.
>
> 1. 사람의 실수로 발생할 수 있는 문제를 사전에 예방할 수 있다.
> 2. 항상 균일한 품질의 결과를 얻을 수 있다.
> 3. 자동화를 통해 배포 절차를 간소화할 수 있다.

## 2. 실습 저장소 클론

```bash
mkdir ~/projects/k8sinfra-book-practice
cd ~/projects/k8sinfra-book-practice
git clone https://github.com/sysnet4admin/_Book_k8sInfra
```

![2. 실습 저장소 클론 화면 01](step-01.png)

## 3. 버추얼박스 설치하기 (macOS)

```bash
## Homebrew 개발자 모드 활성
export HOMEBREW_DEVELOPER=1

## Clone 받은 저장소의 virtualbox.rb 파일을 통해 설치
brew install --cask ~/projects/k8sinfra-book-practice/_Book_k8sInfra/ch2/2.1.1/virtualbox-v7.2.8/virtualbox.rb
```

![3. 버추얼박스 설치하기 (macOS) 화면 01](step-02.png)

![3. 버추얼박스 설치하기 (macOS) 화면 02](step-03.png)

> [!CAUTION] 설치 실패
> - 문제: `brew install --cask ~/projects/k8sinfra-book-practice/_Book_k8sInfra/ch2/2.1.1/virtualbox-v7.2.8/virtualbox.rb`
> - 오류: `Warning: Cask 'virtualbox' is unavailable: No Cask with this name exists.`
> - **원인 (Homebrew 7.0.22)**
>     - 최신 Homebrew는 파일 경로로 Cask를 설치할 수 없음
>     - `export HOMEBREW_DEVELOPER=1`로도 해결되지 않음

> [!CAUTION] 해결: 공식 dmg로 설치 (→ Homebrew로 관리되지 않음)
> 1. [https://download.virtualbox.org/virtualbox/7.2.8/](https://download.virtualbox.org/virtualbox/7.2.8/)  접속
> 2. `VirtualBox-7.2.8-…-macOSArm64.dmg` 다운로드
> 3. dmg를 열고 `VirtualBox.pkg` 실행
>
>     ![3. 버추얼박스 설치하기 (macOS) 화면 03](step-04.png)
>
> 4. 차단되면 시스템 설정 → 개인정보 보호 및 보안에서 허용
> 5. `VBoxManage --version`으로 7.2.8 확인
>
>     ![3. 버추얼박스 설치하기 (macOS) 화면 04](step-05.png)

## 4. 베이그런트 설치 (macOS)

베이그런트는 사용자의 요구에 맞게 시스템 자원을 할당, 배치, 배포해 두었다가 필요할 때 시스템을 사용할 수 있는 상태로 만들어 준다. 이를 프로비저닝(Provisioning)이라고 하는데, 프로비저닝을 해 두면 필요할 때 환경을 매우 쉽고 간단하게 구현할 수 있다.

> [!CAUTION]
> 위와 동일한 이유로 homebrew 설치가 불가능하다.  
> 따라서, 공식 dmg 파일로 설치한다.

### 해결: 공식 dmg로 설치

1. [https://releases.hashicorp.com/vagrant/2.4.9/](https://releases.hashicorp.com/vagrant/2.4.9/)  접속
2. `vagrant_2.4.9_darwin_arm64.dmg` 다운로드
3. dmg를 열고 안의 `.pkg` 실행 후 안내에 따라 설치
    
    ![4. 베이그런트 설치 (macOS) 화면 01](step-06.png)
    
4. 차단되면 시스템 설정 → 개인정보 보호 및 보안에서 허용
5. 터미널을 새로 열고 `vagrant --version`으로 `Vagrant 2.4.9` 확인
    
    ![4. 베이그런트 설치 (macOS) 화면 02](step-07.png)
    

## 5. 베이그런트 구성 및 테스트

1. `vagrant init` 명령을 실행해 프로비저닝에 필요한 기본 코드를 생성한다.  
(`~/projects/k8sinfra-book-practice/hashicorp` 경로를 실습 공간으로 지정하고 진행)
    
    ```bash
    ## 실습 디렉토리 생성
    mkdir ~/projects/k8sinfra-book-practice/hashicorp
    
    ## 베이그런트 초기화
    cd ~/projects/k8sinfra-book-practice/hashicorp
    vagrant init
    ```
    
    ![5. 베이그런트 구성 및 테스트 화면 01](step-08.png)
    
    > [!NOTE] 자주 사용하는 베이그런트 명령
    > | 베이그런트 명령 | 설명 |
    > | --- | --- |
    > | vagrant init | 프로비저닝을 위한 기초 파일을 생성한다. |
    > | vagrant up | Vagrantfile을 읽어 프로비저닝을 진행한다. |
    > | vagrant halt | 베이그런트에서 다루는 가상 머신을 종료한다. |
    > | vagrant destroy | 베이그런트에서 관리하는 가상 머신을 삭제한다. |
    > | vagrant ssh | 베이그런트에서 관리하는 가상 머신에 ssh로 접속한다. |
    > | vagrant provision | 베이그런트에서 관리하는 가상 머신에 변경된 설정을 적용한다. |
    
2. 자동 생성된 Vagrantfile(베이그런트 스크립트 파일)의 내용을 열어 `config.vm.box = "base"` 코드를 확인한다.
    
    ![5. 베이그런트 구성 및 테스트 화면 02](step-09.png)
    
3. `vagrant up` 명령을 바로 실행한다. 그럼 아래의 에러가 발생한다.
    
    이는 설치하려는 이미지가 ‘base’로 명시되어 있으나 베이그런트가 해당 이미지를 찾지 못해 발생하는 에러이다.
    
    ![5. 베이그런트 구성 및 테스트 화면 03](step-10.png)
    
4. 에러의 원인이었던 설치할 운영 체제 이미지를 선택한다. (필요에 맞게 수정되어 제공된 이미지를 이용)
    
    ![5. 베이그런트 구성 및 테스트 화면 04](step-11.png)
    
5. `vagrant up` 실행 및 가상머신이 정상적으로 생성 되었는지 확인한다.
    
    ![5. 베이그런트 구성 및 테스트 화면 05](step-12.png)
    
    ![5. 베이그런트 구성 및 테스트 화면 06](step-13.png)
    
6. 터미널에서 `vagrant ssh` 명령으로 설치된 우분투 리눅스에 접속 및 정상 접속을 확인한다.
    
    ```bash
    ## SSH 접속
    vagrant ssh
    
    ## Uptime 및 Hostname 확인
    uptime
    hostname
    ```
    
    ![5. 베이그런트 구성 및 테스트 화면 07](step-14.png)
    
7. 설치 테스트 종료 후 `vagrant destroy -f` 명령으로 가상 머신을 삭제한다.  
(VirtualBox GUI로 삭제해도 무방하다.)
    
    ![5. 베이그런트 구성 및 테스트 화면 08](step-15.png)
