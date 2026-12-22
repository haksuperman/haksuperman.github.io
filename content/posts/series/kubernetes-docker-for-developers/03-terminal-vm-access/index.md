---
title: 터미널 프로그램으로 가상 머신 접속하기
linkTitle: 1.3. 터미널 프로그램으로 가상 머신 접속하기
date: '2026-12-22T20:34:10+09:00'
draft: false
collection: series
seriesId: kubernetes-docker-for-developers
seriesOrder: 30
tags:
- Kubernetes
- Vagrant
- Tabby
- SSH
---

## 1. 타비(Tabby) 설치하기

아래 링크에서 설치한다. (이미 설치되어 있는 관계로 생략한다.)

[https://github.com/Eugeny/tabby](https://github.com/Eugeny/tabby)

## 2. 타비에서 가상 머신에 접속하기 위한 설정하기

이전 글에서 설치한 가상 머신(cp-k8s, w1-k8s, w2-k8s, w3-k8s)에 접속할 수 있도록 구성한다.

1. Settings → Profiles & connections → New → New profile
    
    ![2. 타비에서 가상 머신에 접속하기 위한 설정하기 화면 01](step-01.png)
    
2. SSH connection 선택
    
    ![2. 타비에서 가상 머신에 접속하기 위한 설정하기 화면 02](step-02.png)
    
3. 세션 정보 입력
    - Name : cp-k8s
    - Group : kubernetes-cluster(github_sysnet4admin)
    - Color : #23a1e0
    - Host : 127.0.0.1
    - Port : 2250
    - Username : root
    - Password : vagrant
        
        ![2. 타비에서 가상 머신에 접속하기 위한 설정하기 화면 03](step-03.png)
        
4. 위와 동일한 방법으로 아래 추가 3대의 가상 머신 세션을 생성한다.
    
    
    | Name | w1-k8s | w2-k8s | w3-k8s |
    | --- | --- | --- | --- |
    | Group | kubernetes-cluster(github_sysnet4admin) | kubernetes-cluster(github_sysnet4admin) | kubernetes-cluster(github_sysnet4admin) |
    | Color | #8cb63c | #8cb63c | #8cb63c |
    | Host | 127.0.0.1 | 127.0.0.1 | 127.0.0.1 |
    | Port | 2249 | 2248 | 2247 |
    | Username | root | root | root |
    | Password | vagrant | vagrant | vagrant |

> [!WARNING]
> 포트는 생성된 가상머신에 따라 달라질 수 있다.  
> `vagrant port <가상 머신 이름>` 명령을 실행해 각 가상 머신 포트를 확인한다.
>
> ![2. 타비에서 가상 머신에 접속하기 위한 설정하기 화면 04](step-04.png)

## 3. 타비로 다수의 가상 머신에 접속하고 사용해 보기

1. cp-k8s 접속 정보 세션 항목에서 접속 아이콘을 클릭한다.
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 01](step-05.png)
    
2. 호스트 키(known_hosts, 알려진 호스트)를 확인하는 경고 창에서 Accept and remember key를 클릭해 해당 내용을 기억하고 다시 물어보지 않도록 한다.
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 02](step-06.png)
    
3. 정상 접속을 확인한다.
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 03](step-07.png)
    
4. w1-k8s, w2-k8s, w3-k8s에 동일한 방법으로 접속을 확인한다.
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 04](step-08.png)
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 05](step-09.png)
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 06](step-10.png)
    
5. Split → 4분할 + Switch profile을 통해 아래와 같이 각 세션을 구성한다.
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 07](step-11.png)
    
6. Focus all panes를 통해 모든 세션에 동일한 명령어를 입력할 수 있다.  
(Focus all panes → `uptime`)
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 08](step-12.png)
    
7. Save as profile을 통해 현재 세션 정보를 저장할 수 있다.  
(Save as profile → `all-k8s` -> OK)
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 09](step-13.png)
    
8. `vagrant destroy -f` 명령을 실행해 생성한 모든 가상 머신을 삭제한다.
    
    ![3. 타비로 다수의 가상 머신에 접속하고 사용해 보기 화면 10](step-14.png)
