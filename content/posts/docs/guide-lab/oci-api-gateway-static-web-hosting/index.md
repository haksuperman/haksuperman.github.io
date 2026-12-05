---
title: "OCI API Gateway + Object Storage를 통한 정적 웹 페이지 호스팅"
date: "2026-12-05T21:47:00+09:00"
draft: false
collection: docs
docCategory: guide-lab
tags: ["OCI", "API Gateway", "Object Storage"]
---

## 1. 목적 및 구성 개요

OCI Object Storage를 정적 파일 저장소로 활용하고, OCI API Gateway를 방문자가 접속하는 HTTPS 진입점으로 사용한다. Oracle 정적 웹 호스팅 튜토리얼과 HTTP Backend의 경로 변수 기능을 참고하되, Bucket을 전체 공개하지 않고 **읽기 전용 Pre-Authenticated Request(PAR)**와 Single HTTP Backend를 사용하는 방식으로 구성한다.

**구축 범위:** HTML, CSS, JavaScript 및 이미지 등 정적 파일을 Public API Gateway의 HTTPS URL로 제공한다. 서버 측 실행 코드나 동적 웹 서버 구축은 포함하지 않는다.

> [!NOTE] INFO · Gateway 구성 방식
> API Gateway는 서비스의 진입점으로 사용하며, 운영 목적에 따라 Gateway, Deployment, Route를 분리하여 구성할 수 있다.
>
> | 운영 유형 | 구성 방식 | 예시 |
> | --- | --- | --- |
> | 정적 웹사이트 전용 | Gateway 1개, Deployment 1개 | `/` → Object Storage |
> | 하나의 웹 애플리케이션 | 동일 Gateway의 Deployment 안에 여러 Route 구성 | `/`, `/api/login`, `/api/users` |
> | 여러 서비스를 제공하는 공용 Gateway | 서비스별 Deployment 및 Path Prefix 분리 | `/portal`, `/orders`, `/products` |
> | 독립적인 운영·보안 영역 | Gateway 분리 고려 | 웹사이트와 업무 API, Public과 Private, 개발과 운영 환경 |
>
> **본 가이드에서는 정적 웹사이트 전용 Public API Gateway**를 구성한다.
> 방문자가 Gateway 도메인의 루트(`/`)로 접속하도록 Deployment의 Path Prefix를 `/`로 지정한다. 동일 Gateway에서 여러 Deployment를 운영하려는 경우에는 서비스별 Prefix를 별도로 설계한다.

**구성 흐름**

```
사용자 브라우저
   └─ HTTPS GET → OCI API Gateway (Public Endpoint)
                     └─ HTTP Backend (읽기 전용 PAR URL)
                           └─ OCI Object Storage Bucket
                                ├─ index.html
                                └─ assets/
                                     ├─ css/style.css
                                     ├─ js/app.js
                                     └─ images/logo.svg
```

## 2. Object Storage Bucket 생성

실습 전 OCI Console에 로그인하고 **리전(ap-seoul-1 등) 및 사용할 Compartment를 선택**한다. 신규 리소스를 구축할 수 있도록 Bucket, PAR, VCN, Subnet, API Gateway 생성·관리 IAM 권한이 필요하다. 이 문서에서는 기존 Private Endpoint를 재사용하지 않는다.

1. OCI Console → **Storage → Object Storage & Archive Storage → Buckets** 이동.
2. Compartment 선택 후 **Create Bucket** 클릭.
3. Bucket 생성 설정을 입력한다.
    - Bucket Name: `example-static-web-bucket` (예시)
    - Default Storage Tier: Standard
    - Bucket Visibility: Private (기본 비공개 상태 유지)
    - Encryption: 관리 요구사항에 맞게 선택 (예: Oracle-managed keys)
4. **Create**를 클릭하여 Bucket을 생성한다.
5. 생성된 Bucket의 **Visibility가 Private**인지 확인하고, **Namespace**와 **Bucket Name**을 기록한다. 이 Bucket에는 공개할 사이트 파일만 보관하며, 이후 읽기 전용 PAR로 접근한다.

## 3. 실제 프로젝트 구조와 정적 파일 업로드

웹 사이트의 HTML, CSS, JavaScript, 이미지 파일을 로컬에서 작성한 후, 배포용 `dist/` 폴더에 복사한다.
이후 `dist/` 내부의 파일을 폴더 구조 그대로 Object Storage Bucket에 업로드한다.
이를 통해 웹 페이지에서 요청하는 파일 경로와 Object Storage에 저장된 Object 이름이 일치하도록 구성한다.

브라우저에서 실행되는 파일은 Java `.java`가 아닌 **JavaScript `.js`**이다.

### 3.1 권장 소스/배포 폴더 구조

먼저 프로젝트 디렉터리와 정적 파일을 저장할 하위 디렉터리를 생성한다.

```bash
mkdir -p oci-static-site/public/assets/{css,js,images}
cd oci-static-site
```

3.2~3.5절의 예제 소스를 각 파일 경로에 저장한다. `dist/`는 3.6절에서 생성한다. 최종 프로젝트 구조는 다음과 같다.

```
oci-static-site/
├── public/                     # 배포할 정적 파일 원본
│   ├── index.html
│   └── assets/
│       ├── css/style.css
│       ├── js/app.js
│       └── images/logo.svg
└── dist/                       # 실제 업로드 대상(상대경로 유지)
    ├── index.html
    └── assets/
        ├── css/style.css
        ├── js/app.js
        └── images/logo.svg
```

**운영 원칙:** Object Storage의 Object 이름을 `index.html`, `assets/css/style.css`, `assets/js/app.js`, `assets/images/logo.svg`로 유지한다.
`dist/` 디렉터리 자체를 Object 이름에 포함하지 않도록 한다(배포 기준 경로가 dist라면 dist의 내용만 업로드).

### 3.2 예제 소스: public/index.html

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>OCI 정적 웹 호스팅</title>
  <link rel="stylesheet" href="./assets/css/style.css">
  <script defer src="./assets/js/app.js"></script>
</head>
<body>
  <main class="container">
    <h1>OCI API Gateway + Object Storage</h1>
    <p id="status">JavaScript 로딩 중...</p>
    <button id="checkButton" type="button">정적 파일 확인</button>
    <img src="./assets/images/logo.svg" alt="테스트 로고" width="64">
  </main>
</body>
</html>
```

### 3.3 예제 소스: public/assets/css/style.css

```css
body { margin: 0; font-family: system-ui, sans-serif; background: #f4f7fb; color: #182330; }
.container { max-width: 720px; margin: 8vh auto; padding: 32px; background: white; border-radius: 12px; }
button { padding: 10px 16px; cursor: pointer; }
```

### 3.4 예제 소스: public/assets/js/app.js

```jsx
document.addEventListener("DOMContentLoaded", () => {
  const status = document.querySelector("#status");
  status.textContent = "JavaScript 정상 로딩";
  document.querySelector("#checkButton").addEventListener("click", () => {
    status.textContent = "HTML · CSS · JS 정상 응답 확인";
  });
});
```

### 3.5 예제 소스: public/assets/images/logo.svg

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="64" height="64" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="12" fill="#2563eb"/>
  <text x="32" y="42" text-anchor="middle" fill="white" font-size="28">OCI</text>
</svg>
```

### 3.6 빌드/업로드

위 예시는 순수 HTML/CSS/JS이므로 **npm, Maven, Java 빌드가 필요 없다**. 소스 폴더를 dist로 복사한 후 결과물을 업로드하면 된다.

```bash
mkdir -p dist
cp -a public/. dist/
find dist -type f | sort
```

![image.png](figure-01.png)

OCI CLI로 업로드할 수 있는 환경이라면(인증 권한 필요) 예시:

```bash
oci os object bulk-upload \
  --profile <VALID_PROFILE> \
  --namespace-name <NAMESPACE> \
  --bucket-name <BUCKET> \
  --src-dir ./dist \
  --content-type auto \
  --overwrite
```

- **CLI 실행 전에 현재 디렉터리가 `oci-static-site/`인지 확인**한다.
CLI 인증은 로컬 API Key 또는 Instance Principal 등 정상 설정된 방식을 사용한다.
- 업로드 결과에서 성공/실패 항목을 검사하고, Object 목록의 이름이 `index.html`, `assets/css/style.css`, `assets/js/app.js`, `assets/images/logo.svg`인지 확인한다.
- CLI가 없거나 인증이 안 되면 Console에서 `dist` 하위 파일을 **상대 경로를 유지하여** 업로드한다.
- MIME을 확인한다: HTML=`text/html`, CSS=`text/css`, JS=`text/javascript` 또는 호환 JavaScript MIME, SVG=`image/svg+xml`.
- React/Vue 등 프레임워크를 사용하는 경우에는 **프로덕션 빌드의 dist 산출물**을 동일하게 배포한다. 정적 사이트에서 Java `.java` 파일을 직접 실행하지 않는다.

    ![image.png](figure-02.png)

    ![image.png](figure-03.png)


## 4. 읽기 전용 PAR 생성 및 단독 검증

**목표:** Private Bucket에 저장된 `index.html`, CSS, JS, SVG를 API Gateway HTTP Backend가 읽도록 **Bucket 범위의 읽기 전용 Pre-Authenticated Request(PAR)**를 생성한다.

| 항목 | 설정 또는 확인 |
| --- | --- |
| Console 경로 | Bucket → Pre-Authenticated Requests → Create Pre-Authenticated Request |
| 범위 | **AnyObjectRead** — 사이트 파일이 여러 개이므로 특정 Object 전용 PAR은 적합하지 않음 |
| 권한 | 읽기만 허용. Bucket Listing과 쓰기 권한은 불필요하면 제거 |
| 만료 | 실제 만료 날짜·시간·시간대 확인. 예: `20261231T2359-KST` |
| URL | 발급된 Access URI를 비밀로 보관. 화면 캡처·문서에 토큰 미노출 |

### 4.1 Console에서 PAR 생성

1. Bucket의 PAR 관리 화면으로 이동한다.

    ![image.png](figure-04.png)

2. Bucket에 있는 Object를 읽는 범위와 만료 시각을 지정한다.

    ![image.png](figure-05.png)

3. 생성된 URL을 복사한다. 해당 URL은 **접근 권한이 포함된 비밀값**이다.

    ![image.png](figure-06.png)


### 4.2 Gateway 구성 전 직접 PAR 검증

발급된 Bucket 범위 PAR의 `/o/` 뒤에 **Object 이름**을 붙여 직접 조회한다. 아래 `<PAR_OBJECT_PREFIX>`는 실제 발급된 URL에서 Object 이름을 제외한 부분으로 바꾼다.

```bash
curl -i '<PAR_OBJECT_PREFIX>index.html'
curl -i '<PAR_OBJECT_PREFIX>assets/js/app.js'
```

| 검사 | 통과 기준 |
| --- | --- |
| 상태 코드 | 각 파일 **HTTP 200** |
| 파일 내용 | 실제 HTML 및 JS Object 내용 |
| Content-Type | HTML `text/html`, JS 유효한 JavaScript MIME |
| 실패할 때 | Object 이름, PAR 유형·범위·만료, PAR 생성자 권한, 인코딩 확인 |

![image.png](figure-07.png)

![image.png](figure-08.png)

![image.png](figure-09.png)

> [!IMPORTANT] IMPORTANT · PAR 접근 링크 보호
> **PAR 토큰은 Bearer Secret처럼 취급한다.** API Gateway에 인증을 구성해도 PAR 원본 URL이 유출되면 해당 권한으로 Object Storage에 직접 접근할 수 있다. 만료 전 신규 PAR 발급 → Gateway Backend 교체 → 재검증 → 기존 PAR 폐기 순서를 준비한다.

## 5. API Gateway 네트워크 준비 및 Gateway 생성

**정적 웹 호스팅의 두 통신 방향을 구분한다:** (1) 사용자 브라우저 → API Gateway의 **HTTPS 진입**, (2) API Gateway → Object Storage PAR Backend의 **HTTPS 송신**. 라우팅과 방화벽을 각각 확인한다.

### 5.1 방화벽 — TCP 443

| 방향 | NSG / Security List | 확인 사항 |
| --- | --- | --- |
| 클라이언트 → API Gateway | **Ingress TCP 443** | Public Gateway는 허용할 인터넷 CIDR, Private Gateway는 접근 가능한 내부 네트워크 CIDR |
| API Gateway → Object Storage | **Egress TCP 443** | PAR HTTPS URL이 가리키는 Object Storage Endpoint로 송신 |
| 응답 | Stateful 여부 확인 | Stateless 규칙이면 역방향 허용 규칙까지 검토 |

### 5.2 IGW · NGW · SGW의 역할

| Gateway | 핵심 역할 | 외부 사용자 → API Gateway | Gateway → Object Storage PAR |
| --- | --- | --- | --- |
| **Internet Gateway (IGW)** | **Public Subnet의 공개 인터넷 접속 경로** | Public API Gateway 공개 접근에 사용 | 공개 Object Storage Endpoint 접근 가능 |
| **NAT Gateway (NGW)** | **Private Subnet에서 시작한 인터넷 송신** | 외부 신규 연결을 받지 못함 | 공개 Object Storage Endpoint 접근 가능 |
| **Service Gateway (SGW)** | **지원되는 OCI 서비스로 사설 접근** | 외부 인터넷 진입을 제공하지 않음 | Object Storage 서비스 CIDR로 접근 가능 |

> [!WARNING] WARNING · Service Gateway는 인터넷 진입 경로가 아님
> **SGW만으로는 인터넷 사용자가 API Gateway에 접속할 수 없다.**
>
> 공개 정적 웹사이트의 **Public API Gateway**에 외부에서 접속하려면 Public Subnet 및 IGW 진입 경로와 Ingress TCP 443이 필요하다.
>
> SGW는 **API Gateway → Object Storage Backend** 방향이며, NGW는 사설 리소스의 **아웃바운드 전용** 경로다. PAR은 접근 권한, 네트워크 Gateway는 통신 경로다.

### 5.3 Public Subnet의 라우팅

**Public API Gateway는 Public Regional Subnet에 배치한다.** SGW는 Backend 통신에 사용할 수 있지만 인터넷에서 Public Gateway에 들어오는 IGW를 대체하지 못한다.

| Subnet Route Table | Object Storage PAR | 제약 / 역할 |
| --- | --- | --- |
| `0.0.0.0/0 → IGW` | 가능 | 외부 사용자 접근 및 공개 Object Storage URL 방향 |
| `OCI <region> Object Storage → SGW` | 가능 | OCI Object Storage Backend 송신만 담당 |
| **IGW + Object Storage 전용 SGW** | 가능 | 사용자 진입은 IGW, Bucket Backend는 SGW |
| **IGW + All Services SGW** | **동일 Route Table에서 불가** | Oracle가 비대칭 라우팅 가능성으로 제한 |

> [!WARNING] WARNING · Public Subnet의 IGW·SGW 조합
> **Public Subnet에서 IGW와 SGW를 함께 사용하려면:**
> `0.0.0.0/0 → IGW`와 `All <region> Services → SGW` 조합은 OCI Console/API에서 지원되지 않는다. 반면 **`OCI <region> Object Storage → SGW`** 전용 서비스 라우트는 IGW와 함께 사용할 수 있다. SGW 설정에서도 Object Storage 서비스를 허용해야 한다.

### 5.4 Private Subnet의 라우팅

**Private Subnet에는 Private API Gateway를 배치한다.** 일반 인터넷 사용자는 Private Gateway에 직접 접속하지 못하며 VCN 및 VPN/FastConnect 같은 사설 연결 경로가 필요하다.

| Subnet Route Table | PAR Backend | 의미 |
| --- | --- | --- |
| `0.0.0.0/0 → NGW` | 가능 | 인터넷 송신용 |
| `All <region> Services → SGW` | 가능 | Object Storage 포함 지원 OCI 서비스 |
| **NGW + All Services SGW** | **가능** | OCI 서비스는 SGW, 일반 인터넷은 NGW |
| **NGW + Object Storage 전용 SGW** | 가능 | Bucket 목적지만 SGW 경유 |

> [!NOTE] INFO · Private Subnet의 인터넷 송신
> **Private Subnet은 IGW를 직접 인터넷 송신 경로로 사용하지 않는다.** 인터넷 송신에는 NGW, OCI 서비스에는 SGW를 사용한다. **NGW + All Services SGW를 함께 설정할 수 있다.** 다만 SGW만으로 Object Storage에 접근하는 경우에는 NGW가 필수가 아니다.

### 5.5 API Gateway 생성

1. OCI Console → **Developer Services → API Management → Gateways → Create Gateway**.
2. Name과 Compartment를 지정하고, **Certificate는 Default**를 선택한다. (API Gateway에서 제공하는 기본 HTTPS 인증서 사용)

    ![image.png](figure-10.png)

3. **Visibility Type: Public**, **IP Mode: IPv4**를 선택하고 VCN 및 Public Regional Subnet을 지정한다. API Gateway를 생성할 Regional Subnet에는 최소 32개의 사용 가능한 IP 주소가 확보되어 있어야 한다.

    ![image.png](figure-11.png)

    ![image.png](figure-12.png)

4. Reserved IP 적용이 필요한 경우 IP address configuration options를 펼쳐 생성된 Reserved IP를 선택한다.

    ![image.png](figure-13.png)

5. Endpoint Type과 Subnet의 관계, 해당 Subnet의 Route Table, Ingress/Egress TCP 443, DNS를 확인한다.
6. 생성 후 상태 **Active**와 Endpoint URL을 기록한다. 아직 Deployment가 없으므로 웹사이트가 표시되는 단계는 아니다.

    ![image.png](figure-14.png)


## 6. API Deployment 설정

### 6.1. Basic information

1. Gateway가 **Active** 상태인지 확인하고 **Deployments 탭 → Create Deployment**를 선택한다.
2. **Basic information**을 다음과 같이 설정한다.
    - Name: `example-static-web-deployment`
    - Path Prefix: `/`

    ![image.png](figure-15.png)

    > [!IMPORTANT] IMPORTANT · 루트 Path Prefix 제약
    > **Path Prefix: `/` 설정 시 제약사항**
    >
    > Path Prefix를 `/`로 지정하면 해당 API Gateway에는 하나의 Deployment만 생성할 수 있다. 이미 다른 Deployment가 존재하면 루트 Prefix의 Deployment를 생성할 수 없다.
    >
    > - **별도 Deployment:** 기존 Deployment의 Path Prefix가 `/`라면 별도의 `/login` Deployment를 동일 Gateway에 생성할 수 없다. 여러 Deployment가 필요하면 `/staticweb`, `/login`과 같이 서로 다른 Prefix로 구성한다. 기존 Deployment의 Prefix는 직접 변경할 수 없으므로 재생성하거나 별도 API Gateway를 사용한다.
    > - **동일 Deployment 내 Route:** Path Prefix가 `/`인 기존 Deployment에 `/`, `/{req*}`, `/login` 등의 Route를 추가하고 각 Route의 Backend를 설정하는 것은 가능하다.
    >
    > 즉, **제한되는 것은 Deployment 개수이며 Route 개수가 아니다.**

3. 한 Gateway Origin에서 HTML/CSS/JS를 제공하는 경우에는 기본적으로 별도의 CORS 설정이 필요하지 않다. 다른 Origin으로 요청하는 서비스가 있다면 별도 확인한다.
4. **API Logging Policies → Execution Log Level**은 **Information**으로 선택한다.


    | 로그 수준 | 기록 범위 | 특징 |
    | --- | --- | --- |
    | **Information** | 정보·경고·오류 | **선택:** 초기 구축과 Backend 연결 점검에 적합 |
    | Warning | 경고·오류 | 일반 정보 로그를 줄이고 이상 징후 확인 |
    | Error | 오류 | 오류 위주로 최소한 기록 |

    ![image.png](figure-16.png)

    > [!WARNING] WARNING · 로그 수집 설정과 PAR 노출
    > **참고:**
    >
    > Logging Policy에서 로그 수준을 정하는 것과 실제 로그 수집을 활성화하는 것은 구분된다. 필요하면 Deployment 생성 후 **Logs**에서 Execution/Access Log를 활성화하고, 로그에 PAR 토큰이 노출되지 않도록 확인한다.


### 6.2. Authentication

일반 공개 정적 사이트라면 **No Authentication**을 선택한다. 사내 전용 사이트라면 별도 인증을 설계한다.

![image.png](figure-17.png)

### 6.3. Routes - `/`

Deployment 생성 마법사의 Routes 화면에서 루트 경로를 먼저 등록한다. 웹사이트 기본 페이지인 `index.html`을 반환하는 Route이다.

1. **Routes → Add route**를 선택한다.
2. **Path 및 Methods**를 설정한다.
    - Path: `/`
    - Methods: `GET`

        ![image.png](figure-18.png)

3. **Add a single backend**를 선택하고 Backend를 설정한다.
    - Backend Type: `HTTP`
    - URL: `index.html`의 읽기 전용 PAR GET URL
    (예: `https://objectstorage.ap-seoul-1.oraclecloud.com/p/<Token>/n/<Namespace>/b/example-static-web-bucket/o/index.html` )
    - **Connection establishment timeout in seconds**(Backend 연결 수립 제한 시간)**:** `60` (기본 값)
    - **Request transmit timeout in seconds**(Backend로 요청 전송 시 제한 시간)**:** `10` (기본 값)
    - **Reading response timeout in seconds**(Backend 응답 읽기 제한 시간)**:** `10` (기본 값)
    - **Disable SSL verification**(HTTPS Backend의 인증서 검증 유지)**:** 체크 해제

        ![image.png](figure-19.png)

4. **Create**를 선택하여 Route를 등록한다.

### 6.4. Routes - `/{req*}`

HTML·CSS·JS·SVG 등 정적 파일 요청을 처리하는 Route를 등록한다.

1. **Routes → Add route**를 선택한다.
2. **Path 및 Methods**를 설정한다.
    - Path: `/{req*}`
    - Methods: `GET`

        ![image.png](figure-20.png)

3. **Add a single backend**를 선택하고 Backend를 설정한다.
    - Backend Type: `HTTP`
    - URL: Bucket 범위 읽기 PAR URL 뒤에 `${request.path[req]}`를 붙인다.
    (예: `https://objectstorage.ap-seoul-1.oraclecloud.com/p/<TOKEN>/n/<NAMESPACE>/b/example-static-web-bucket/o/${request.path[req]}`)
    - Connection establishment timeout in seconds: `60` (기본값)
    - Request transmit timeout in seconds: `10` (기본값)
    - Reading response timeout in seconds: `10` (기본값)
    - Disable SSL verification: 체크 해제

        ![image.png](figure-21.png)


    `{req*}`는 요청 경로를 캡처하며, `${request.path[req]}`는 이를 Backend URL에 치환한다. Bucket 안에서 동일한 PAR로 모든 정적 파일을 제공하므로 확장자별 Backend 규칙을 추가할 필요가 없다.

4. **Create**를 선택하여 Route를 등록한다.

### 6.5. Routes 경로 확인

1. Routes 목록에 `GET /`와 `GET /{req*}` 두 개가 있는지 확인한다.

    ![image.png](figure-22.png)

2. **Next → Review → Create**를 선택하여 API Deployment를 생성하고, 상태가 **Active**인지 확인한다. 배포 후 루트 경로가 우선 선택되는지와 정적 자산 요청이 정상 처리되는지 검증한다.

> [!NOTE] INFO · Single Backend와 Multiple Backends 비교
> **Single Backend와 Multiple Backends — 언제 사용하는가?**
>
> | 구분 | Single Backend | Multiple Backends |
> | --- | --- | --- |
> | 적합한 경우 | 동일 Bucket·PAR로 모든 정적 파일을 제공 | 요청 조건에 따라 다른 Backend 또는 응답을 선택 |
> | 구성 예시 | `/assets/css/style.css`, `/assets/js/app.js`를 동일 Bucket으로 전달 | HTML은 Bucket A, 이미지는 Bucket B로 전달 |
> | 요청 분기 | 단일 Backend URL에 경로 변수를 치환 | Path, Header, Query 등의 조건으로 Backend 선택 |
> | 추가 활용 | 확장자에 관계없이 새 정적 파일 제공 | 특정 경로에 Functions 연결, SPA 경로만 `index.html`로 Fallback, 허용된 파일 패턴만 전달 |
>
> **이번 가이드에서는 Single Backend를 권장한다.** 동일 Bucket과 동일 PAR URL을 사용하므로 파일 확장자별로 같은 URL을 반복 등록할 이유가 없다. Multiple Backends는 요청별로 서로 다른 서비스·Bucket·응답 또는 정책을 적용할 필요가 있는 경우에 사용한다. SPA Fallback을 설정할 경우 누락된 JS/CSS까지 HTML로 반환하지 않도록 분기 조건을 설계한다.
>
> Oracle의 정적 웹 호스팅 튜토리얼에서는 Multiple Backends를 사용하지만, [Context Variables](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycontextvariables.htm) 공식 문서에 따라 Single HTTP Backend URL에서도 경로 변수 치환이 가능하다. 실제 PAR과의 결합은 배포 후 검증한다.

## 7. 요청 경로와 Object Storage 객체 매핑

- `GET /`: 기본 페이지인 `index.html`로 연결한다.
- `GET /{req*}`: 요청 경로를 `${request.path[req]}`로 받아 동일 Bucket의 해당 객체를 조회한다.

| 브라우저 요청 경로 | Object Storage 객체 이름 | 적용 Route |
| --- | --- | --- |
| `/` | `index.html` | `GET /` |
| `/index.html` | `index.html` | `GET /{req*}` |
| `/assets/css/style.css` | `assets/css/style.css` | `GET /{req*}` |
| `/assets/js/app.js` | `assets/js/app.js` | `GET /{req*}` |
| `/assets/images/logo.svg` | `assets/images/logo.svg` | `GET /{req*}` |

> [!NOTE] INFO · 객체 이름 기준
> Object 이름은 `dist/` 아래의 상대 경로와 일치해야 하며, `dist/` 자체는 Object 이름에 포함하지 않는다. 다음 장에서 위 경로별 접근 및 응답을 검증한다.

## 8. 배포된 정적 웹사이트 검증

Deployment 상태가 **Active**이면 Gateway URL을 통해 기본 페이지와 정적 파일의 정상 응답을 확인한다.

### 8.1 curl 검증

4.2절과 동일하게 기본 HTML과 JavaScript 파일 두 개만 확인한다. 이를 통해 루트 Route와 경로 변수 치환 Route를 검증한다. URL과 응답 헤더 및 본문은 출력하지 않고 상태 코드와 Content-Type만 확인한다.

```bash
# 실제 Gateway Deployment URL을 먼저 변수에 설정 (마지막 / 포함)
BASE='https://<GATEWAY_HOST>/'
```

```bash
curl -sS -o /dev/null -w '/ : %{http_code} %{content_type}\n' "${BASE}"
curl -sS -o /dev/null -w 'JS : %{http_code} %{content_type}\n' "${BASE}assets/js/app.js"
```

![image.png](figure-23.png)

### 8.2 브라우저 검증

1. Gateway Deployment URL을 브라우저에서 열어 페이지 및 이미지가 정상 표시되는지 확인한다. 페이지의 버튼을 클릭해 JavaScript 동작도 확인한다.
2. 개발자 도구 **Network** 탭에서 HTML, CSS, JS, SVG 요청의 정상 응답(200 또는 캐시 사용 시 304)과 PAR 토큰 비노출 여부를 확인한다. 개별 요청의 상세 화면을 따로 캡처할 필요는 없다.

    ![image.png](figure-24.png)


## 9. 장애 발생 시 확인 순서

> [!CAUTION] ERROR · HTTP 502/504
> Backend 연결 오류가 발생하면 Gateway의 Egress TCP 443과 목적지 라우팅, DNS·TLS를 확인한 뒤 PAR 직접 GET 결과와 비교한다.

| 증상 | 순서대로 점검 |
| --- | --- |
| API Gateway URL에 접속 불가 | Gateway Public/Private 타입 → Subnet 진입 경로(IGW 등) → Ingress TCP 443 → Deployment Active |
| HTTP 502/504, Backend 연결 오류 | Gateway Egress TCP 443 → Backend 목적지 Route Table(IGW/NGW/SGW) → DNS/TLS → 직접 PAR GET |
| Object Storage 401/403 | PAR URL·만료·읽기 범위 → 발급자 권한 → 대상 Object 존재 여부 |
| Gateway 404 | Deployment Path Prefix → `GET /{req*}` → Path 변수 치환 → Object 경로 |
| HTML만 정상, CSS/JS/SVG 누락 | 해당 Object의 PAR 직접 GET → `${request.path[req]}` 치환 → MIME |
| 자산 요청에 HTML이 200으로 반환 | Backend URL 매핑 및 별도 Fallback 설정 여부 확인 |
| 브라우저 MIME 오류 | 업로드된 Object의 Content-Type 및 응답 헤더 |
| SPA 새로고침 시 404 | SPA Fallback 규칙 설계 |
| CORS 오류 | 요청 Origin 차이와 Gateway/Backend CORS 정책 |
| PAR 만료로 갑자기 중단 | PAR 유효기간, 신규 PAR 교체 여부 및 Backend URL 확인 |

## 10. 참고: 보안 및 운영 시 고려사항

아래 내용은 구축 실습 완료 이후 실제 서비스를 운영하거나 변경할 때 참고할 사항이다.

### 10.1 보안 관리

- **Bucket 접근 권한:** Bucket은 Private으로 유지하고, 읽기 전용 PAR의 접근 범위를 최소화한다. 공개 웹사이트용 객체만 해당 Bucket에 보관한다.
- **PAR 토큰 보호:** 문서, 화면 캡처, 소스 저장소, 브라우저 등에 원본 PAR URL이 노출되지 않도록 관리한다.
- **네트워크 보안:** 사용자 → API Gateway 진입 경로와 API Gateway → Object Storage 송신 경로를 구분하여 방화벽 및 라우팅 정책을 관리한다.
- **HTTPS 통신:** Backend의 TLS 인증서 검증을 유지한다.

### 10.2 서비스 운영

- **PAR 유효기간 관리:** 만료 전에 신규 PAR을 발급하여 두 Route의 Backend URL을 변경하고 정상 동작을 확인한 뒤 기존 PAR을 폐기한다.
- **정적 파일 배포:** 객체 경로, Content-Type 및 캐시 정책을 관리한다. 파일 변경 후에는 브라우저와 API Gateway를 통해 정상 제공 여부를 확인한다.
- **오류 응답:** 존재하지 않는 파일의 응답과 SPA를 사용하는 경우의 Fallback 정책을 서비스 특성에 맞게 관리한다.
- **모니터링 및 비용:** Gateway 로그, 오류 응답, 요청량, Object Storage 사용량 및 관련 비용을 정기적으로 살펴본다.

---

**Oracle 공식 참고 문서**

- 전체 구성: [Object Storage + API Gateway 정적 웹 호스팅](https://docs.oracle.com/en/learn/oci-api-gateway-web-hosting/index.html)
- PAR 생성 및 권한: [Pre-Authenticated Requests](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingpreauthenticatedrequests.htm)
- API Gateway 생성: [Creating an API Gateway](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycreatinggateway.htm)
- API Gateway Subnet 요구사항: [Create a VCN to Use with API Gateway](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycreatingvcn.htm)
- Deployment: [Creating an API Deployment](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycreatingdeployment.htm)
- HTTP Backend: [HTTP/HTTPS Backend URL](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewayusinghttpbackend.htm)
- Route와 동적 Backend: [Dynamically Selecting Back Ends](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaydynamicroutingbasedonrequest_topic.htm)
- Path 변수 치환: [Context Variables](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycontextvariables.htm)
- Service Gateway: [Access to Oracle Services](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/servicegateway.htm)
- IGW + SGW 충돌 제약: [Known Issues for Networking](https://docs.oracle.com/en-us/iaas/Content/Network/Reference/known_issues_for_networking.htm)
