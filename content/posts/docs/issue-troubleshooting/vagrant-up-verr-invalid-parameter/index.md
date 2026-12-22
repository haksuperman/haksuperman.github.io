---
title: '[트러블슈팅] vagrant up 실패: VERR_INVALID_PARAMETER'
date: '2026-12-22T18:49:31+09:00'
draft: false
collection: docs
docCategory: issue-troubleshooting
tags:
- Vagrant
- VirtualBox
- macOS
- Apple Silicon
---

## 환경

- Mac mini (Apple Silicon), macOS
- VirtualBox 7.2.8r173730
- Vagrant 2.4.9
- Vagrantfile: `private_network`, ip `192.168.1.10`

## 증상

`vagrant up` 중 VM 부팅 단계에서 실패

```
VBoxManage: error: Error: vmnet_start_interface returned 1001 (VERR_INVALID_PARAMETER).
VBoxManage: error: Failed to attach the network LUN (VERR_INVALID_PARAMETER)
```

![image.png](image.png)

## 원인

host-only 네트워크(Mac과 VM을 연결하는 전용 네트워크)의 시작과 끝 주소가 모두 `192.168.1.0`이라, **Mac에서 네트워크를 만드는 단계에서 실패**한 것으로 판단한다. VM에 지정한 IP `192.168.1.10`은 문제가 아니다.

1. `Vagrantfile`에 VM의 IP를 `192.168.1.10`으로 지정한다.
2. Vagrant가 네트워크를 만들면서 시작과 끝을 모두 `192.168.1.0`으로 지정한다.
3. Mac은 시작 주소를 자기 주소(게이트웨이)로 사용한다.
4. `.0`은 네트워크 자체를 가리키는 주소(네트워크 주소)라 쓸 수 없어, Mac의 네트워크 기능을 시작하는 `vmnet_start_interface`가 실패한다.
5. 연결할 네트워크가 없어 VM이 켜지지 못한다.

### 판단 근거

1. **공유기 대역 충돌이 아님:** 공유기는 `192.168.45.x`라, VM에 지정한 `192.168.1.10`과 겹치지 않는다.
    
    ```bash
    route -n get default | grep -E "gateway|interface"
    ```
    
    ![image.png](image-1.png)
    
2. **실제 설정값:** LowerIP와 UpperIP가 모두 `192.168.1.0`이다.
    
    ```bash
    VBoxManage list hostonlynets
    ```
    
    ![image.png](image-2.png)
    
3. **범위만 바꿔 해결됨:** `Vagrantfile`은 그대로 두고 네트워크의 시작·끝 주소만 바꾸자 VM이 정상 실행됐다.
4. **Vagrant 자체 소스 코드:** 고정 IP를 쓰면 네트워크 주소(`.0`)를 시작과 끝에 똑같이 넣는다. ([version_7_0.rb, v2.4.9](https://raw.githubusercontent.com/hashicorp/vagrant/v2.4.9/plugins/providers/virtualbox/driver/version_7_0.rb)의 `create_host_only_network`)
    
    ```ruby
    addr = IPAddr.new(options[:adapter_ip])
    opts[:upper] = opts[:lower] = addr.mask(opts[:netmask]).to_range.first.to_s
    ```
    
5. **Apple 공식 문서:** vmnet의 시작 주소는 게이트웨이 주소로 쓰이고, 그 뒤부터 끝 주소까지가 DHCP 할당 범위다. ([vmnet_start_address_key](https://developer.apple.com/documentation/vmnet/vmnet_start_address_key))
    
    > *This address to use as the gateway address. The framework places subsequent address up to and including vmnet_end_address_key in the DHCP pool.*
    > 

## 해결

1. 네트워크 이름과 범위 확인
    
    ```bash
    VBoxManage list hostonlynets
    ```
    
    ![image.png](image-3.png)
    
2. 주소 범위 수정 (이름과 IP 대역은 1번 결과에 맞게 변경)
    
    ```bash
    VBoxManage hostonlynet modify --name=vagrantnet-vbox1 --lower-ip=192.168.1.1 --upper-ip=192.168.1.254 --netmask=255.255.255.0
    ```
    
    ![image.png](image-4.png)
    
3. 네트워크 이름과 범위 재확인
    
    ```bash
    VBoxManage list hostonlynets
    ```
    
    ![image.png](image-5.png)
    
4. 다시 실행
    
    ```bash
    vagrant up
    ```
    
    ![image.png](image-6.png)
    
    ![image.png](image-7.png)
    

## 결과

범위 수정 후 `cp-k8s`가 `running`이고, `eth1`에 `192.168.1.10`이 할당됐다.

1. VM 정상 실행 유무
    
    ```bash
    vagrant status
    ```
    
    ![image.png](image-8.png)
    
2. 지정 IP 할당 유무
    
    ```bash
    vagrant ssh -c "ip -4 addr show"
    ```
    
    ![image.png](image-9.png)
    

## 재발 시

Vagrant가 생성한 네트워크가 삭제되고 다시 만들어지면 범위가 `.0`으로 돌아갈 수 있다.

`vagrant up` 실패 → 범위 수정 → `vagrant up` 순서로 처리한다.

## 참고

- [Vagrant 2.4.9 VirtualBox 7.0 드라이버 코드](https://raw.githubusercontent.com/hashicorp/vagrant/v2.4.9/plugins/providers/virtualbox/driver/version_7_0.rb)
- [Apple vmnet_start_address_key 문서](https://developer.apple.com/documentation/vmnet/vmnet_start_address_key)
