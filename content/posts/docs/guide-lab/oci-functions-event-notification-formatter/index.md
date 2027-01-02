---
title: "OCI Functions를 통한 OCI Event Notification(JSON) Formatter 구성"
date: "2027-01-02T19:30:00+09:00"
draft: false
collection: docs
docCategory: guide-lab
tags: ["OCI", "OCI Functions", "Events", "Notifications", "Developer Services"]
---
## 1. 아키텍처 개요

> [!NOTE] OCI Event Notification Formatter
> OCI에서 발생하는 이벤트를 감지하고 원본 JSON을 운영자가 읽기 쉬운 메시지로 가공하여 Slack으로 전달하는 서버리스 알림 아키텍처이다.

### 1.1 배경 및 목적

#### 1.1.1. AS-IS — 기존 알림 방식

OCI Events Rules가 감지한 이벤트를 Notifications로 바로 보내면 Slack에 원본 JSON이 그대로 도착한다. 아래는 DBCS 백업 실패 알림이다. 필요한 정보는 실패 상태와 원인 두 줄이지만 50줄이 넘는 본문에서 직접 찾아야 한다.

![image.png](figure-01.png)

#### 1.1.2. 기존 방식의 문제점

| 문제점 | 운영 영향 |
| --- | --- |
| 실패 여부와 원인이 긴 JSON 중간에 묻혀 있음 | 장애인지 바로 알 수 없어 초기 대응이 늦어짐 |
| 서비스마다 이벤트 구조가 다름 | 담당자가 매번 구조를 해석해야 함 |
| OCID, 생성자 계정 등 불필요한 정보까지 전달됨 | 핵심 정보를 찾기 어렵고 내부 정보가 채널에 노출됨 |

#### 1.1.3. TO-BE — 메시지 포맷팅 계층 추가

OCI Functions가 JSON에서 필요한 항목만 골라 메시지로 가공한 뒤 Notifications에 발행한다. 같은 백업 실패 이벤트가 다음과 같이 도착한다.

![image.png](figure-02.png)

### 1.2 구성도 및 동작 흐름

```
                 OCI Tenancy
 ┌────────────────────────────────────────────┐
 │ OCI Resources                              │
 │ DBCS / Compute / Object Storage ...        │
 │                    │                       │
 │                    ▼                       │
 │ OCI Events Rules                           │
 │ 이벤트 필터링 및 Function 호출                  │
 │                    │                       │
 │                    ▼                       │
 │ ┌────────────────────────────────────────┐ │
 │ │ VCN                                    │ │
 │ │ ┌────────────────────────────────────┐ │ │
 │ │ │ Private Subnet                     │ │ │
 │ │ │ OCI Functions                      │ │ │
 │ │ │  ① JSON Parser                     │ │ │
 │ │ │  ② Slack Formatter                 │ │ │
 │ │ └─────────────────┬──────────────────┘ │ │
 │ │                   │ HTTPS : 443        │ │
 │ │                   ▼                    │ │
 │ │           Service Gateway              │ │
 │ └───────────────────┬────────────────────┘ │
 │                     ▼                      │
 │            OCI Notifications               │
 │               Slack Topic                  │
 └─────────────────────┬──────────────────────┘
                       ▼
                     Slack
```

| 순서 | 구성 요소 | 역할 |
| --- | --- | --- |
| 1 | OCI Resources | 백업 실패, 재부팅 등 이벤트 발생 |
| 2 | Events Rules | 조건에 맞는 이벤트를 감지하여 Function 호출 |
| 3 | Functions | JSON에서 필요한 항목을 골라 Slack 메시지로 가공 |
| 4 | Service Gateway | Private Subnet에서 인터넷을 거치지 않고 Notifications API에 접근 |
| 5 | Notifications | Slack Topic에 발행된 메시지를 Slack으로 전송 |

Function의 발행 권한은 Dynamic Group과 IAM Policy로 부여하고, 호출 및 발행 결과는 OCI Logging으로 확인한다.

### 1.3 설계 원칙

- **보안:** Function은 Private Subnet에서 실행하며 인터넷 경로와 API Key가 필요하지 않다. 이벤트는 OCI 테넌시 안에서 처리한다.
- **확장성:** 특정 서비스에 종속되지 않는다. 감시할 이벤트를 추가할 때는 코드 수정 없이 Events Rule만 추가한다.
- **운영 효율:** 관리형 서비스와 Code-only 배포를 사용하여 서버와 컨테이너 이미지를 관리할 필요가 없다.

## 2. 알림 메시지 설계

### 2.1 제목 아이콘과 심각도

| 아이콘 | 표시되는 경우 | 제목 예시 |
| --- | --- | --- |
| 🔴 | 심각도가 Critical, Error, Failure이거나 상태가 FAILED, ERROR | [OCI][CRITICAL], [OCI][FAILED] |
| 🟠 | 심각도가 Warning이거나 상태가 OFFLINE, DOWN, UNAVAILABLE 등 | [OCI][WARNING], [OCI][OFFLINE] |
| 🟢 | 이벤트 이름이 _CLEARED로 끝나거나 상태가 SUCCEEDED | [OCI][CLEARED] |
| ℹ️ | 심각도가 Information | [OCI][INFORMATION] |
| 🔔 | 위에 해당하지 않는 일반 이벤트 | [OCI], [OCI][UPDATING] |

심각도는 이벤트에 값이 있을 때만 제목과 Severity 항목에 표시한다. 백업 실패처럼 심각도가 없는 이벤트는 상태를 제목에 표시한다.

### 2.2 표시 항목 기준

| 구분 | 항목 |
| --- | --- |
| 항상 표시 | Resource, Compartment, Event Time (UTC) |
| 값이 있을 때 표시 | Severity, 상태(최대 3개), 실패 사유 등 진단 메시지(최대 2개) |
| 우선순위에 따라 최대 3개 표시 | DB·노드·인스턴스 이름 → 사용량 → 버전, Shape 등 |
| 표시하지 않음 | OCID 등 ID, 태그, 원본 JSON |
| 제거 또는 마스킹 | 비밀번호, 토큰, 키, 생성자 계정, URL, 이메일 주소 |

서비스별로 정해진 목록이 아니라 필드 이름의 의미를 기준으로 항목을 고른다.

## 3. 구축 준비 및 단계별 구성

### 3.1 구축 순서 및 사전 준비

| 단계 | 구성 작업 | 완료 확인 |
| --- | --- | --- |
| 1 | 네트워크 | SGW / Route Table / NSG |
| 2 | Notifications | Slack Topic 생성 및 Subscription Active |
| 3 | Functions Application 및 배포 | Function 생성 확인 |
| 4 | IAM / Function 설정 | 정책 및 Topic 연결 |
| 5 | Function Logging 활성화 | Invocation Log Active |
| 6 | Function Invoke 및 실제 발행 | 포맷과 수신 검증 |
| 7 | Events Rule 연동 | 실제 이벤트 E2E 검증 |

#### 3.1.1. 사전 준비

| 준비 항목 | 내용 | 본 가이드의 예시 |
| --- | --- | --- |
| Region / Compartment | 리소스를 생성할 리전과 Compartment | ap-seoul-1 / haksu |
| VCN / Private Subnet | Function을 배치할 네트워크 | haksu-VCN / haksu-Pri-SB |
| Identity Domain | Dynamic Group을 생성할 도메인 | OracleIdentityCloudService |
| Slack Webhook URL | 알림을 받을 채널의 Incoming Webhook URL. Slack에서 미리 발급하며 3.3에서 사용 | `<SLACK_WEBHOOK_URL>` |
| 작업 권한 | 테넌시 관리자 또는 권한을 부여받은 배포 담당자 | `<DEPLOYER_GROUP>` |

> [!IMPORTANT] 배포 담당자 IAM 권한 (비관리자인 경우)
> 관리자가 배포 담당자 그룹에 다음 권한을 부여한다.
>
> ```
> Allow group OracleIdentityCloudService/<DEPLOYER_GROUP> to manage functions-family in compartment haksu
> Allow group OracleIdentityCloudService/<DEPLOYER_GROUP> to use virtual-network-family in compartment haksu
> Allow group OracleIdentityCloudService/<DEPLOYER_GROUP> to manage cloudevents-rules in compartment haksu
> ```
>
> - Identity Domain, 그룹명 및 Compartment는 실제 환경에 맞게 변경한다. Default 도메인은 접두어를 생략할 수 있다.
> - 위 정책에는 네트워크 리소스 생성 및 변경(3.2), Topic 및 Subscription 생성(3.3), Logging(3.8), Cloud Shell 권한이 포함되어 있지 않다. 필요한 권한을 추가하거나 관리자가 해당 작업을 수행한다.
> - Dynamic Group과 IAM Policy 생성(3.6)은 관리자가 수행한다.
>
> [공식 참고 문서 — Functions IAM 정책](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionscreatingpolicies.htm)

※ 리소스 이름은 모두 예시이며 기존 리소스가 있으면 실제 이름으로 대체한다.\
`<FUNCTION_OCID>`, `<IDENTITY_DOMAIN>` 등 꺾쇠괄호로 표시된 값은 실제 환경 값으로 치환하며 꺾쇠괄호 자체는 입력하지 않는다.

※ All ICN Services의 ICN은 서울 리전 코드이다. 다른 리전에서는 해당 리전의 All ... Services in Oracle Services Network 항목을 선택한다.

### 3.2 네트워크 설정

#### 3.2.1. Service Gateway

1. Service Gateways에서 haksu-SGW의 상태가 Available이며 All ICN Services in Oracle Services Network가 설정되어 있는지 확인한다.
    
    ![image.png](figure-03.png)
    
2. (Optional) Service Gateway가 없다면, 아래의 순서로 생성한다.
    
    내비게이션 메뉴 → Networking → Virtual Cloud Networks → haksu-VCN → Service Gateways → Create Service Gateway
    

#### 3.2.2. Private Subnet Route Table

1. Private Subnet에 연결된 Route Table에 All ICN Services in Oracle Services Network → haksu-SGW 경로가 있는지 확인한다. 이미 있으면 그대로 사용한다.
    
    ![image.png](figure-04.png)
    
2. 경로가 없다면 Add Route Rules를 클릭하여 Destination은 All ICN Services in Oracle Services Network, Target은 haksu-SGW로 추가한다.

> [!WARNING]
> 캡처의 Route Table은 다른 용도와 함께 사용하는 기존 Private Subnet의 설정으로, NAT Gateway(0.0.0.0/0)와 DRG 경로가 포함되어 있다. 이 경로들은 본 구성에 필요하지 않다. 전용 Subnet을 새로 만들 경우 Service Gateway 경로만 추가한다.

#### 3.2.3. Functions 전용 Network Security Group (NSG)

1. haksu-VCN → Security 탭 → Network Security Groups → Create Network Security Group으로 전용 NSG를 생성한다.
    - Name: haksu-event-rules-formatter-nsg
    - Compartment: haksu (VCN의 실제 Compartment 확인)
    - VCN: haksu-VCN
2. NSG의 Security Rules에서 Add Rules를 선택하여 다음 Egress 규칙을 추가한다. 
    
    
    | 구분 | 설정 |
    | --- | --- |
    | 방향 | Egress |
    | Stateless | No (Stateful) |
    | Destination Type | Service |
    | Destination Service | All ICN Services in Oracle Services Network |
    | Protocol | TCP |
    | Source Port | All |
    | Destination Port | 443 |
    
    ![image.png](figure-05.png)
    

> [!NOTE] NSG 구성 시 참고 사항
> - Ingress: 규칙이 필요하지 않다. Events는 Functions의 관리형 Endpoint로 호출한다.
> - Egress: 위의 TCP 443 규칙만 추가한다. Slack 전송은 Notifications가 담당하므로 Function에 인터넷 경로가 필요하지 않다.
> - Security List: NSG와 Subnet Security List의 허용 규칙은 함께 적용되므로 기존 Security List의 허용 범위도 확인한다.
>
> **공식 참고 문서**
>
> - [Functions Application에 NSG 연결](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsusingnsgs.htm) · [Network Security Groups](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/networksecuritygroups.htm)
> - [Functions VCN/Subnet 설정](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionscreatingvcn.htm) · [Functions Private Network Access](https://docs.oracle.com/en-us/iaas/Content/Functions/Concepts/functionsprivateaccess.htm)
> - [Service Gateway](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/servicegateway.htm) · [지원 서비스 목록](https://www.oracle.com/apac/cloud/networking/private-service-access/service-gateway-and-psa-supported-services/)

### 3.3 Notifications Topic 및 Subscription

1. OCI Console → Observability & Management → Notifications → Topics → Create Topic을 클릭하여 다음 Topic을 생성한다.
    
    
    | Topic Name | Subscription Protocol | 수신 대상 |
    | --- | --- | --- |
    | haksu-event-rules-formatter-slack-topic | Slack | `<SLACK_WEBHOOK_URL>` |
2. Topic의 상세 화면 → Subscriptions → Create Subscription을 클릭하여 위 표에 맞게 등록한다. 상세 화면의 Topic OCID는 3.7에서 사용하므로 기록해 둔다.
3. Subscription의 Confirm 후 상태가 Active인지 확인한다.
    
    ![image.png](figure-06.png)
    

> [!WARNING] Subscription 승인
> - Subscription을 생성하면 Slack 채널로 승인 링크가 전송된다. 링크를 열어 승인하기 전까지는 Pending 상태이며 알림이 전달되지 않는다.
> - 승인 링크는 3일간 유효하다.

> [!NOTE] 전용 Topic을 사용하는 이유
> - Notifications는 동일 Topic의 모든 Active Subscription에 본문을 전달한다. 원본 JSON을 전달하는 기존 Topic과 섞이지 않도록 전용 Topic을 사용한다.

공식 문서: [Slack Subscription](https://docs.oracle.com/en-us/iaas/Content/Notification/Tasks/create-subscription-slack.htm) · [Publish Message](https://docs.oracle.com/en-us/iaas/Content/Notification/Tasks/publishingmessages.htm)

### 3.4 Functions Application 및 배포 환경

1. OCI Console → Developer Services → Functions → Applications → Create Application을 클릭한다.
2. 아래 값을 입력하고 Application을 생성한다.
    
    
    | 항목 | 값 |
    | --- | --- |
    | Name | haksu-event-rules-formatter-app |
    | VCN | haksu-VCN |
    | Subnet | haksu-Pri-SB |
    | Shape | GENERIC_X86 |
    
    ![image.png](figure-07.png)
    
3. 생성된 Application의 Details → Network information → Network security groups에서 haksu-event-rules-formatter-nsg를 연결한다.
    
    ![image.png](figure-08.png)
    

> [!WARNING]
> Shape는 Application 생성 후 변경할 수 없다. 3.5.2에서 생성하는 ZIP은 x86_64용이므로 반드시 GENERIC_X86을 선택한다.

### 3.5 범용 Formatter 배포 (Code-only)

#### 3.5.1. Cloud Shell에서 Formatter 코드 저장

{{% details title="Formatter 전체 코드 (클릭하여 펼치기)" closed="true" %}}

```python
import io
import json
import logging
import re
from itertools import islice, chain
from datetime import datetime, timezone

# 서비스 이름에 의존하지 않는 공통 필드 분류 규칙
# 민감정보 필터는 휴리스틱이며 운영 환경에서 추가 검토 필요.
SENSITIVE = re.compile(
    r"password|secret|token|credential|(?:private|public|access).?key|"
    r"authorization|cookie|webhook|createdby|identity|email|certificate|"
    r"ssh|sqltext|statementtext|headers|requestbody|responsebody|"
    r"api.?key|auth.?key|connectionstring|username",
    re.I
)
SKIP_CONTAINERS = {"freeformtags", "definedtags", "systemtags",
                   "securityattributes", "request", "response"}
SENSITIVE_VALUE = re.compile(
    r"(?i)https?://[^\s]+|\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\b|"
    r"\bBearer\s+\S+"
)
# 키의 의미를 기준으로 우선순위를 부여. 서비스별 목록이 아니다.
SUMMARY_RULES = (
    re.compile(r"^(severity|severitylevel|lifecycle(state|message|details)|"
               r"status|state|health(status)?|error(code|message)?|reason|"
               r"result|outcome|.*action(type)?)$"),
    re.compile(r"^(host(name)?|node(name)?|instance(name)?|"
               r"db(name|uniquename)|database(name|uniquename)|"
               r"listenername|component|componentname|backuptype|"
               r"resourcename|affectedresource|targetname)$"),
    re.compile(r"^(description|message)$"),
    re.compile(r"(utilization|percentage|freespace|capacity|threshold|"
               r"(o?cpu|memory|disk|storage|usage).*(count|size|used|free|"
               r"percentage|capacity|utilization|usage)|"
               r"publicaccesstype|isfailover)$"),
    re.compile(r"(version|shape(name)?|availability|available|"
               r"enabled|attached|name|namespace|size(in\w+)?|count|"
               r"licensetype|access(type)?|recovery)$"),
)
PHASE_LABELS = {"begin": "begin", "end": "end"}
SEVERITIES = {"critical", "error", "warning", "information", "failure"}
BAD_STATES = {"failed", "failure", "error", "offline", "down", "unavailable",
              "degraded", "needs_attention"}
FAILURE_STATES = {"failed", "failure", "error"}
SUCCESS_STATES = {"success", "succeeded", "successful"}
DIAGNOSTIC_KEYS = ("lifecycleDetails", "lifecycleMessage", "errorMessage",
                   "reason", "message", "description", "errorCode")
STATE_KEYS = ("lifecycleState", "status", "state", "healthStatus",
              "health", "result", "outcome", "severity", "severityLevel")
# 표시 길이 및 들여쓰기 (진단 메시지는 원인이 잘리지 않도록 길게 허용)
VALUE_LIMIT, DIAGNOSTIC_LIMIT = 400, 1500
INDENT = " " * 4
# Common technical acronyms only, not a service/event mapping.
ACRONYMS = {"api", "cpu", "ocpu", "gpu", "db", "cdb", "pdb", "id", "ocid",
            "ip", "url", "uri", "vcn", "nsg", "vm", "ssh", "sql", "rman",
            "ad", "utc", "kst", "gb", "gbs", "mb", "mbs", "tb", "iops", "ha"}

def normalize_key(value):
    return re.sub(r"[^a-z0-9]", "", str(value).lower())

def as_dict(value):
    return value if isinstance(value, dict) else {}

def clip(text, limit):
    return text if len(text) <= limit else text[:limit - 1].rstrip() + "…"

def value_text(value, limit=VALUE_LIMIT):
    if value is None or (isinstance(value, str) and
                         value.strip().lower() in ("", "null", "none", "n/a")):
        return "-"
    if isinstance(value, (dict, list, bool)):
        value = json.dumps(value, ensure_ascii=False)
    text = " ".join(str(value).split())
    return clip(SENSITIVE_VALUE.sub("[REDACTED]", text), limit)

def first_text(*values):
    # For service names, accept meaningful string values only.
    for value in values:
        if isinstance(value, str):
            text = value_text(value)
            if text != "-":
                return text
    return "-"

def field_label(path):
    # Split camelCase, PascalCase, snake_case and acronym runs; keep nested
    # context instead of flattening unrelated fields to the same leaf label.
    if path.startswith("additionalDetails."):
        path = path[len("additionalDetails."):]
    labels = []
    for part in path.split("."):
        part = re.sub(r"([KMGT]B)s(?![a-z])", r"\1", part)  # GBs -> GB
        part = re.sub(r"([A-Z]+)([A-Z][a-z])", r"\1 \2", part)
        part = re.sub(r"([a-z0-9])([A-Z])", r"\1 \2", part)
        part = re.sub(r"[_-]+", " ", part)
        words = part.split()
        labels.append(" ".join(w.upper() if w.lower() in ACRONYMS
                               else w[:1].upper() + w[1:] for w in words))
    return " / ".join(labels)

def detail_priority(path):
    leaf = normalize_key(path.rsplit(".", 1)[-1])
    # State before diagnostic explanation, regardless of alphabetical order.
    if leaf in {"lifecyclestate", "status", "state", "healthstatus", "severity",
                "severitylevel", "health", "result", "outcome"}:
        return 0
    rank = next((i for i, rule in enumerate(SUMMARY_RULES)
                 if rule.search(leaf)), None)
    return 0.25 if rank == 0 else rank

def parse_timestamp(value):
    if not isinstance(value, str) or not value:
        return None
    try:
        dt = datetime.fromisoformat(value.replace("Z", "+00:00"))
        return dt if dt.tzinfo is not None else None
    except ValueError:
        return None

def detail_value_text(value, limit=VALUE_LIMIT):
    # 시간대가 명시된 시간만 UTC로 표시하고, 그 외에는 원본 값을 유지한다.
    dt = parse_timestamp(value)
    if dt is None:
        return value_text(value, limit)
    return dt.astimezone(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC")

def flatten(value, prefix="", depth=0):
    if depth > 6:
        return
    if isinstance(value, dict):
        for key, item in value.items():
            if SENSITIVE.search(str(key)) or normalize_key(key) in SKIP_CONTAINERS:
                continue
            path = f"{prefix}.{key}" if prefix else str(key)
            yield from flatten(item, path, depth + 1)
    elif isinstance(value, list):
        for index, item in enumerate(value[:20]):
            yield from flatten(item, f"{prefix}[{index}]", depth + 1)
    else:
        is_diagnostic = leaf_key(prefix) in {normalize_key(k) for k in DIAGNOSTIC_KEYS}
        yield prefix, detail_value_text(
            value, DIAGNOSTIC_LIMIT if is_diagnostic else VALUE_LIMIT)

def selected_details(rows, extra_fields=()):
    # 선택적 보강 필드는 Function Config로 전달. 미설정이면 자동 규칙 사용.
    configured = {normalize_key(x) for x in extra_fields if x.strip()}
    ranked = []
    for path, value in rows:
        if value == "-" or value.lower() in ("null", "none", "n/a"):
            continue
        leaf = normalize_key(path.rsplit(".", 1)[-1])
        # URL/ID/OCID 등은 Slack 상세 요약에 기본 포함하지 않는다.
        if leaf.endswith(("ocid", "id", "url", "uri")) or "ocid1." in value.lower():
            continue
        score = detail_priority(path)
        if leaf in configured or normalize_key(path) in configured:
            # 운영 상태와 대상 식별 필드보다 설정 필드를 앞세우지 않는다.
            if score is None or score >= 2:
                score = 1.5
        if score is not None:
            ranked.append((score, path, value))
    ranked.sort(key=lambda item: (item[0], item[1].lower()))
    return [(path, value) for _, path, value in ranked[:3]]

def event_label(event, data, details, event_type):
    # Data Plane 이벤트는 eventName이 존재하면 우선 사용.
    name = next((candidate for candidate in
                 (as_dict(details).get("eventName"), data.get("eventName"),
                  event.get("eventName"))
                 if isinstance(candidate, str) and candidate.strip()), None)
    parts = event_type.split(".")
    suffix = parts[-1].lower()
    phase = PHASE_LABELS.get(suffix)
    if name is None:
        name = parts[-2] if (phase or suffix in SEVERITIES) and len(parts) > 1 else parts[-1]
    label = value_text(name)
    return f"{label} ({phase})" if phase else label

def leaf_key(path):
    return normalize_key(path.rsplit(".", 1)[-1])

def is_identifier(path, value):
    key = leaf_key(path)
    return key.endswith(("ocid", "id", "url", "uri")) or "ocid1." in value.lower()

def diagnostic_rows(entries):
    # 문장 단위로 줄을 나누고 항목 아래에 들여쓰기한다.
    lines = []
    for path, value in entries:
        lines.append(f"- *{field_label(path)}*")
        for sentence in re.split(r"(?<=[.!?])\s+(?=[A-Z])", value):
            lines.append(f"{INDENT}- {sentence}")
    return lines

def bullet_rows(rows):
    # 중첩 필드는 상위 항목 아래에 들여쓰기하여 표시한다.
    lines, previous = [], []
    for path, value in rows:
        *parents, leaf = field_label(path).split(" / ")
        for depth, parent in enumerate(parents):
            if previous[:depth + 1] != parents[:depth + 1]:
                lines.append(f"{INDENT * depth}- *{parent}*")
        lines.append(f"{INDENT * len(parents)}- *{leaf}*: {clip(value, 200)}")
        previous = parents
    return lines

def format_event(event, extra_fields=()):
    if not isinstance(event, dict) or not isinstance(event.get("eventType"), str) or not event["eventType"].strip():
        raise ValueError("OCI eventType is required")

    data = as_dict(event.get("data"))
    details = data.get("additionalDetails")
    detail_dict = as_dict(details)
    event_type = event["eventType"]
    resource = value_text(data.get("resourceName") or data.get("displayName"))
    source = first_text(event.get("source"),
                        event_type.split(".")[2] if len(event_type.split(".")) > 2 else None)
    # Only read the OCI resource hierarchy's service_name as a fallback.
    # No service-name mapping and no other system tag fields are emitted.
    hierarchy = as_dict(as_dict(data.get("systemTags")).get("orcl-resource-hierarchy"))
    service = first_text(detail_dict.get("serviceType"), data.get("serviceType"),
                         hierarchy.get("service_name"), source)
    display_name = event_label(event, data, details, event_type)
    suffix = event_type.split(".")[-1].lower()
    severity = value_text(detail_dict.get("severity") or data.get("severity")
                          or event.get("severity"))
    if severity == "-" and suffix in SEVERITIES:
        severity = suffix.upper()
    state = next((value_text(detail_dict.get(k) or data.get(k))
                  for k in ("lifecycleState", "status", "state")
                  if value_text(detail_dict.get(k) or data.get(k)) != "-"), "-")
    name = value_text(detail_dict.get("eventName") or data.get("eventName")
                      or event.get("eventName"))
    cleared = name.upper().endswith("_CLEARED")
    # Explicit failure takes precedence, even when reported severity is INFORMATION.
    severity_key, state_key = severity.lower(), state.lower()
    state_failed = state_key in FAILURE_STATES or state_key.endswith("_failed")
    if severity_key in ("critical", "error", "failure") or state_failed:
        icon = "🔴"
        label = state.upper() if state_failed else severity.upper()
    elif state_key in BAD_STATES:
        icon, label = "🟠", state.upper()
    elif cleared:
        # CLEARED is a reported event resolution, not overall resource health.
        icon, label = "🟢", "CLEARED"
    elif severity_key == "warning":
        icon, label = "🟠", severity.upper()
    elif state_key in SUCCESS_STATES:
        icon, label = "🟢", state.upper()
    elif severity_key == "information":
        icon, label = "ℹ️", severity.upper()
    else:
        icon = "🔔"
        # 일반 이벤트는 현재 상태(UPDATING, AVAILABLE 등)를 제목에 그대로 표시한다.
        label = next((v.upper() for v in (severity, state)
                      if v != "-" and len(v) <= 30), "")
    prefix = f"[OCI][{label}]" if label else "[OCI]"
    base_title = f"{prefix} {service} - {display_name}"
    title = clip(f"{base_title} - {resource}" if resource != "-" else base_title, 120)
    # 공통 필드와 중복되지 않는 data 하위의 가변 필드도 탐색한다.
    excluded = {"additionalDetails", "resourceName", "displayName",
                "compartmentName", "compartmentId", "resourceId",
                "availabilityDomain", "freeformTags", "freeFormTags",
                "definedTags", "systemTags", "securityAttributes", "eventName"}
    other = {key: val for key, val in data.items() if key not in excluded}
    candidates = [(key, val) for key, val in
                  islice(chain(flatten(details, "additionalDetails"),
                               flatten(other, "data")), 500) if val != "-"]
    # Do not repeat envelope values already displayed in the common fields.
    common_paths = {"additionalDetails.eventName": name, "data.eventName": name,
                    "additionalDetails.serviceType": service, "data.serviceType": service,
                    "additionalDetails.severity": severity, "data.severity": severity}
    candidates = [(path, val) for path, val in candidates
                  if path not in common_paths or val.casefold() != common_paths[path].casefold()]
    # Classify by leaf-key meaning without referencing service/event names.
    diagnostic_keys = {normalize_key(k): i for i, k in enumerate(DIAGNOSTIC_KEYS)}
    diagnostic = sorted(
        (row for row in candidates if leaf_key(row[0]) in diagnostic_keys
         and not is_identifier(*row)),
        key=lambda row: (diagnostic_keys[leaf_key(row[0])], row[0].lower()))
    states = [(path, val) for path, val in candidates
              if leaf_key(path) in {normalize_key(k) for k in STATE_KEYS}]
    # Preserve the field name when reporting state; exclude identical values.
    def unique_values(items):
        seen = set()
        kept = []
        for path, val in items:
            k = (leaf_key(path), val.casefold())
            if k not in seen:
                seen.add(k)
                kept.append((path, val))
        return kept
    diagnostic = unique_values(diagnostic)
    states = unique_values(states)
    reserved = {path for path, _ in diagnostic + states}
    remaining = [(path, val) for path, val in candidates if path not in reserved]
    # 제목, 공통 항목, 상태, 진단 메시지, 부가 정보 순으로 표시한다.
    slack_lines = [
        f"{icon} *{base_title}*",
        f"- *Resource*: {resource}",
        f"- *Compartment*: {value_text(data.get('compartmentName'))}",
        f"- *Event Time*: {detail_value_text(event.get('eventTime'))}",
    ]
    if severity != "-":
        slack_lines.append(f"- *Severity*: {severity}")
    if cleared and label != "CLEARED":
        slack_lines.append("- *Resolution*: CLEARED")
    slack_lines.extend(bullet_rows(
        [(path, value) for path, value in states[:3]
         if value.casefold() not in {label.casefold(), severity.casefold()}]))
    # Diagnostics first, then a bounded selection of context fields.
    slack_lines.extend(diagnostic_rows(diagnostic[:2]))
    slack_lines.extend(bullet_rows(selected_details(remaining, extra_fields)))
    if len(diagnostic) > 2:
        slack_lines.append("- 추가 진단 정보는 OCI Console에서 확인하세요.")
    slack = "\n".join(slack_lines)
    slack = slack.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
    return title, slack

def handler(ctx, data: io.BytesIO = None):
    import oci
    from fdk import response

    # No raw JSON archive or logging; only selected fields are formatted.
    event = json.loads(data.getvalue())
    config = ctx.Config()
    extra_fields = config.get("SLACK_EXTRA_FIELDS", "").split(",")
    title, slack = format_event(event, extra_fields)
    # 기본값은 dry run. 테스트 중 실수로 메시지를 발행하지 않도록 함.
    if config.get("DRY_RUN", "true").lower() == "true":
        return response.Response(
            ctx,
            response_data=json.dumps(
                {"title": title, "slack": slack},
                ensure_ascii=False),
            headers={"Content-Type": "application/json"})

    signer = oci.auth.signers.get_resource_principals_signer()
    # 64KB API 제한보다 작은 안전한 본문 크기
    if len(slack.encode("utf-8")) > 24000:
        suffix = "\n※ 메시지 일부 생략 (크기 한도 초과)"
        slack = slack.encode("utf-8")[:24000 - len(suffix.encode("utf-8"))].decode(
            "utf-8", errors="ignore") + suffix
    try:
        client = oci.ons.NotificationDataPlaneClient(
            {}, signer=signer,
            service_endpoint=config["ONS_SLACK_ENDPOINT"],
            timeout=(5, 15))
        published = client.publish_message(
            config["ONS_SLACK_TOPIC_OCID"],
            oci.ons.models.MessageDetails(title=title, body=slack),
            message_type="RAW_TEXT")
    except Exception as exc:
        # 원인 파악용으로 오류 종류와 상태 코드만 기록한다 (메시지 본문은 제외).
        logging.error("Publish failed event_id=%s error=%s status=%s code=%s",
                      event.get("eventID"), type(exc).__name__,
                      getattr(exc, "status", "-"), getattr(exc, "code", "-"))
        raise RuntimeError("Publish failed") from None
    message_id = published.data.message_id
    logging.info("Publish accepted event_id=%s message_id=%s",
                 event.get("eventID"), message_id)
    return response.Response(
        ctx,
        response_data=json.dumps({"status": "published", "message_id": message_id}),
        headers={"Content-Type": "application/json"})
```

{{% /details %}}

1. 위의 Formatter 전체 코드를 펼쳐 복사한 뒤 PC에서 `func.py` 파일(UTF-8)로 저장한다.\
(Cloud Shell에 직접 붙여넣으면 한글이 깨질 수 있으므로 파일로 업로드한다.)
    
    ![image.png](figure-09.png)
    
2. 우측 상단 Developer tools → CloudShell을 클릭한다.
    
    ![image.png](figure-10.png)
    
3. CloudShell의 우측 상단 Menu → Upload를 선택하여 `func.py`를 업로드한다.\
(파일은 홈 디렉터리(~)에 저장된다.)
    
    ![image.png](figure-11.png)
    
4. 프로젝트 디렉터리를 생성하고 파일을 옮긴 뒤 문법을 확인한다. 오류 메시지 없이 OK가 출력되면 정상이다.
    
    ```bash
    mkdir -p ~/haksu-event-rules-formatter-func/build/archive/function
    cd ~/haksu-event-rules-formatter-func
    mv ~/func.py build/archive/function/func.py
    python3 -c 'compile(open("build/archive/function/func.py", encoding="utf-8").read(), "func.py", "exec")' && echo OK
    ```
    
    ![image.png](figure-12.png)
    

#### 3.5.2. OCI SDK 포함 ZIP 생성

OCI 관리형 Python Runtime은 FDK를 포함하므로 OCI SDK만 설치한다.\
Cloud Shell의 Python 버전과 관계없이 Application의 GENERIC_X86 및 Python 3.12 (Oracle Linux 9) Runtime에 맞는 Linux x86_64 wheel을 다운로드하도록 지정한다.

1. OCI SDK 설치 및 ZIP 패키징 명령을 실행한다.
    
    ```bash
    python3 -m pip install oci --target build/archive/python \
      --python-version 3.12 --implementation cp --abi cp312 \
      --platform manylinux2014_x86_64 \
      --platform manylinux_2_28_x86_64 \
      --platform manylinux_2_34_x86_64 \
      --only-binary=:all: --no-compile &&
    (cd build/archive && zip -r -9 ../haksu-event-rules-formatter.zip function/ python/) &&
    ls -lh build/haksu-event-rules-formatter.zip
    ```
    
    ![image.png](figure-13.png)
    
2. 마지막 ls 출력에서 배포 파일(`build/haksu-event-rules-formatter.zip`)이 생성되었는지 확인한다.
    
    ![image.png](figure-14.png)
    

#### 3.5.3. OCI Console에서 Function 생성

1. Cloud Shell의 파일 다운로드 메뉴에서 `~/haksu-event-rules-formatter-func/build/haksu-event-rules-formatter.zip`을 로컬에 다운로드한다.
    
    ![image.png](figure-15.png)
    
2. Functions Application의 Functions 탭에서 Actions → Create from archive를 클릭한다.
    
    ![image.png](figure-16.png)
    
3. Create function 화면에서 아래 값을 입력한다.
    
    
    | 항목 | 값 |
    | --- | --- |
    | Name | haksu-event-rules-formatter-func |
    | File source | Upload from your device |
    | Archive | `haksu-event-rules-formatter.zip` |
    | Runtime | python312.ol9 |
    | Handler | func.handler |
    | Memory | 256 MB |
    
    ![image.png](figure-17.png)
    
4. Runtime version management는 Function update, Synchronous invocation timeout은 60초로 설정한다.
    
    ![image.png](figure-18.png)
    
5. Detached invocation과 Provisioned concurrency는 아래와 같이 기본값을 유지한다.
    
    ![image.png](figure-19.png)
    
6. Create를 선택하고 생성 상태가 정상인지 확인한 뒤 Function 상세의 OCID를 기록한다. 
    
    ![image.png](figure-20.png)
    

> [!WARNING] Runtime 지원 기간 확인
> - python312.ol9은 2027-04-30에 Deprecated 예정이며, 이후에는 이 Runtime으로 새 Function을 생성할 수 없다.
> - 구축 시점에 [지원 Runtime 목록](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/languagessupportedbyfunctions.htm)을 확인한다. 다른 Python 버전을 선택하면 3.5.2의 `--python-version`, `--abi` 및 `--platform` 값도 해당 Runtime에 맞게 변경한다.
> - 운영 중인 Function은 4.3의 운영 시 고려 사항을 참고한다.

> [!NOTE] 직접 업로드 실패 시 대안 — Object Storage (선택)
> - [Oracle 공식 문서](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-about.htm)의 안내 한도는 직접 업로드 25 MB, Object Storage 250 MB이다. 본 예시의 ZIP(48.7 MiB)은 직접 업로드로 생성되었으나 환경에 따라 제한될 수 있다.
> - 직접 업로드가 용량 제한으로 실패하는 경우에만 비공개 Bucket에 ZIP을 업로드하고 File source에서 Select from object storage를 선택한다.
> - 이때 Functions Application의 Resource Principal에 배포 Archive 읽기 권한이 필요하다. 상세 IAM 정책은 [공식 문서의 Object Storage Archive 권한 예시](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-about.htm)를 참고한다.

공식 문서: [Python Code-only Functions](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-python.htm) · [Creating Code-only Functions](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-creating.htm) · [Runtime 버전](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/languagessupportedbyfunctions.htm)

### 3.6 Dynamic Group / Resource Principal Policy

Function이 OCI Notifications Topic에 메시지를 발행할 수 있도록 Resource Principal 권한을 구성한다. Function 실행 시 별도의 사용자 API Key를 사용하지 않는다.

#### 3.6.1. Dynamic Group 생성

1. OCI Console → Identity & Security → Domains → <Domain명> → Dynamic groups → Create dynamic group을 클릭한다.\
(여기서는 OracleIdentityCloudService 도메인을 사용한다.)
2. 아래 항목을 입력한다.
    - Name : haksu-event-rules-formatter-dg
    - Description : Dynamic group for OCI Event Rules Formatter
        
        ![image.png](figure-21.png)
        
3. Matching rules의 Rule 1에 이전 단계에서 생성한 Function의 OCID를 사용하여 아래 내용을 입력한다. Rule builder 대신 직접 입력한다.
    
    ```
    resource.id = '<Function OCID>'
    ```
    
    ![image.png](figure-22.png)
    
4. Create를 클릭한다.

#### 3.6.2. IAM Policy 생성

1. OCI Console → Identity & Security → Policies → Create policy를 클릭한다.\
Policy를 저장할 Compartment는 haksu의 상위 Compartment 또는 Root를 선택한다. (haksu가 Root의 직접 하위 Compartment라면 Root 선택)
2. 아래 항목을 입력한다.
    - Name : haksu-event-rules-formatter-policy
    - Description : Allow OCI Event Rules Formatter to publish notifications
        
        ![image.png](figure-23.png)
        
3. Policy Builder에서 Show manual editor를 선택하여 다음 Statement를 입력한다.
    
    ```
    Allow dynamic-group OracleIdentityCloudService/haksu-event-rules-formatter-dg to use ons-topics in compartment haksu where request.permission = 'ONS_TOPIC_PUBLISH'
    ```
    
    ![image.png](figure-24.png)
    
4. Create를 클릭한다.

> [!NOTE] Policy 작성 시 참고 사항
> - 지정한 Compartment 안의 Topic에 메시지를 발행하는 권한만 허용한다. Topic 생성·삭제와 구독 관리 권한은 포함하지 않는다.
> - Identity Domain, Dynamic Group 및 Compartment 이름은 실제 환경에 맞게 변경한다. Default 도메인이면 도메인 접두어를 생략할 수 있다.
>
> [공식 참고 문서 — IAM Policy Subject](https://docs.oracle.com/en-us/iaas/Content/Identity/policysyntax/subject.htm)

> [!CAUTION] IAM 권한 반영 및 Resource Principal 토큰 갱신
> - Resource Principal 토큰은 15분간 캐시되므로 권한 변경이 즉시 반영되지 않을 수 있다.
> - 4.1 Publish 검증 시 인증 또는 권한 오류가 발생하면 Policy와 Dynamic Group 설정을 확인하고, 토큰 갱신 시간까지 기다린 후 다시 실행한다.
>
> 공식 문서: [Functions Resource Principal](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsaccessingociresources.htm) · [Creating a Dynamic Group](https://docs.oracle.com/en-us/iaas/Content/Identity/dynamicgroups/To_create_a_dynamic_group.htm) · [Notifications Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/notificationpolicyreference.htm)

### 3.7 Function Configuration (Notifications Topic 연동)

1. Cloud Shell에서 아래 명령을 실행하여 Topic의 API Endpoint를 조회한다. `<ONS_SLACK_TOPIC_OCID>`에는 3.3에서 기록한 Topic OCID를 입력한다.
    
    ```bash
    oci ons topic get \
      --topic-id "<ONS_SLACK_TOPIC_OCID>" \
      --region ap-seoul-1 \
      --query 'data."api-endpoint"' \
      --raw-output
    ```
    
    ![image.png](figure-25.png)
    
2. Function 상세 → Configuration → Manage configuration을 클릭한다.
    
    ![image.png](figure-26.png)
    
3. Add configuration에서 다음 Key/Value를 입력한다. 이미 입력한 값이 있다면 해당 항목을 수정한다.\
Slack Webhook URL은 Subscription에만 등록하며 여기에는 입력하지 않는다.
    
    
    | Key | Value |
    | --- | --- |
    | ONS_SLACK_TOPIC_OCID | haksu-event-rules-formatter-slack-topic의 OCID (`ocid1.onstopic...`) |
    | ONS_SLACK_ENDPOINT | `https://cell1.notification.ap-seoul-1.oci.oraclecloud.com` (1번에서 조회한 값) |
    | DRY_RUN | false |
    
    ![image.png](figure-27.png)
    
    ※ Formatter Function 코드 내 구현에 따라 DRY_RUN 미설정 시, 발송하지 않으므로 false로 입력한다.
    

공식 문서: [Function Configuration 설정](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionspassingconfigparams.htm)

### 3.8 Function Logging 활성화

Function 호출과 메시지 발행 결과를 확인할 수 있도록 테스트 전에 로그를 활성화한다.

1. Functions Application 상세 → Monitoring 탭 → Logs 섹션으로 이동한다.
2. Function Invocation Logs의 Actions(⋯) → Enable Log를 클릭한다.
3. 아래 항목을 입력하고 Enable Log를 클릭한다.
    
    
    | 항목 | 값 |
    | --- | --- |
    | Compartment | haksu |
    | Log Group | 기존 Log Group 선택 또는 Create new group |
    | Log Name | haksu-event-rules-formatter-app_invoke (기본값) |
    | Log Retention | 보관 정책에 맞게 선택 |
4. 로그는 같은 화면의 Log Group 열에서 이름을 클릭하여 확인한다.

공식 문서: [Functions Logging](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsexportingfunctionlogfiles.htm)

## 4. 테스트 및 실제 이벤트 연동

### 4.1 Function 수동 검증

실제 OCI 이벤트 발생 여부와 관계없이 Function(Formatter)의 정상 동작을 먼저 확인한다. Cloud Shell에서 테스트 JSON을 Function에 직접 전달한다.

{{% details title="테스트 JSON (클릭하여 펼치기)" closed="true" %}}

구조는 실제 백업 실패 이벤트와 같으며, 실제 장애로 오인하지 않도록 테스트임을 표시하는 값으로 작성했다.

```json
{
  "eventType": "com.oraclecloud.databaseservice.backupdatabase.end",
  "cloudEventsVersion": "0.1",
  "eventTypeVersion": "2.0",
  "source": "DatabaseService",
  "eventTime": "2027-01-01T00:05:00Z",
  "contentType": "application/json",
  "data": {
    "compartmentId": "ocid1.compartment.oc1..test",
    "compartmentName": "TEST_COMPARTMENT",
    "resourceName": "TEST_BACKUP_FAILED",
    "resourceId": "ocid1.dbbackup.oc1.ap-seoul-1.test",
    "availabilityDomain": "TEST:AP-SEOUL-1-AD-1",
    "freeformTags": {},
    "definedTags": {
      "Oracle-Tags": {
        "CreatedBy": "test-user",
        "CreatedOn": "2027-01-01T00:00:00.000Z"
      }
    },
    "additionalDetails": {
      "timeCreated": "2027-01-01T00:00:00Z",
      "timeUpdated": "2027-01-01T00:05:00Z",
      "lifecycleState": "FAILED",
      "lifecycleDetails": "This is a test event for the OCI Event Notification Formatter. No actual backup failure has occurred.",
      "dbSystemId": "ocid1.dbsystem.oc1.ap-seoul-1.test",
      "dbHomeId": "ocid1.dbhome.oc1.ap-seoul-1.test",
      "dbHomeName": "TESTDB",
      "dbUniqueName": "TESTDB_UNIQUE",
      "dbVersion": "19.31.0.0.0",
      "databaseEdition": "STANDARD_EDITION",
      "autoBackupsEnabled": "false",
      "recoveryWindow": "30",
      "backupDestinationType": "OBJECT_STORAGE",
      "backupType": "Full",
      "databaseId": "ocid1.database.oc1.ap-seoul-1.test",
      "isCdb": true
    },
    "systemTags": {
      "orcl-resource-hierarchy": {
        "service_name": "BASEDB",
        "parent_id_0": "ocid1.dbsystem.oc1.ap-seoul-1.test",
        "parent_id_1": "ocid1.dbhome.oc1.ap-seoul-1.test"
      }
    },
    "securityAttributes": {}
  },
  "eventID": "test-event-0001",
  "extensions": {
    "compartmentId": "ocid1.compartment.oc1..test"
  }
}
```

{{% /details %}}

1. Cloud Shell에서 아래 명령을 실행한다.
    
    ```bash
    cd ~/haksu-event-rules-formatter-func
    cat > sample-backup-failed.json
    ```
    
    위의 테스트 JSON 전체를 복사하여 붙여넣고 Enter, Ctrl+D를 눌러 저장한다. 아래 명령으로 저장된 JSON을 확인한다.
    
    ```bash
    cat sample-backup-failed.json
    ```
    
    ![image.png](figure-28.png)
    
2. Cloud Shell에서 다음 명령으로 Function을 직접 호출한다. 명령을 실행하면 실제 Slack 메시지가 발행된다.\
`<FUNCTION_INVOKE_ENDPOINT>`에는 Function 상세 화면의 Invoke Endpoint 전체(`/actions/invoke`로 끝나는 주소)를 입력한다.
    
    ```bash
    INVOKE_ENDPOINT="<FUNCTION_INVOKE_ENDPOINT>"
    
    oci raw-request \
      --http-method POST \
      --target-uri "$INVOKE_ENDPOINT" \
      --request-body "$(cat sample-backup-failed.json)"
    ```
    
    ![image.png](figure-29.png)
    
3. Function 실행 결과를 확인한다. 정상 발행 시 다음과 같은 응답이 반환된다.
    
    ```json
    {
      "data": {
        "message_id": "<MESSAGE_ID>",
        "status": "published"
      },
      "status": "200 OK"
    }
    ```
    
    message_id는 Notifications가 메시지를 접수했음을 의미하며 실제 수신을 보장하지 않으므로 Slack에서 수신 여부를 확인한다.
    
4. Slack에 수신된 알림에서 FAILED 상태, Lifecycle Details, 시간 표기, 굵은 글씨와 들여쓰기가 아래와 같은지 확인한다.
    
    ![image.png](figure-30.png)
    

공식 문서: [Invoking Functions](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsinvokingfunctions.htm)

### 4.2 Events Rule 설정 및 최종 테스트 (DBCS Backup Failure)

DBCS 백업이 실패하면 Function을 호출하도록 Events Rule을 생성한다.

#### 4.2.1. Events Rule 생성

1. OCI Console → Observability & Management → Events Service → Rules에서 대상 DBCS가 위치한 Compartment를 선택하고 Create Rule을 클릭한다.
2. 아래 표의 값을 위에서부터 순서대로 입력한다.\
(두 번째 조건(Attribute)은 Add Condition을 클릭하여 추가한다.)
    
    
    | 화면 영역 | 항목 | 입력값 |
    | --- | --- | --- |
    | Create Rule | Display name | haksu-EventRules-DBCS-Backup-FAILED |
    | Rule Conditions — 조건 1 | Condition | Event Type |
    | Rule Conditions — 조건 1 | Service name | Database |
    | Rule Conditions — 조건 1 | Event type (2개 선택) | Database - Automatic Backup End<br>Database - Create Backup End |
    | Rule Conditions — 조건 2 | Condition | Attribute |
    | Rule Conditions — 조건 2 | Attribute name | lifecycleState |
    | Rule Conditions — 조건 2 | Attribute values | FAILED |
    | Actions | Action type | Functions |
    | Actions | Function compartment | haksu |
    | Actions | Function application | haksu-event-rules-formatter-app |
    | Actions | Function | haksu-event-rules-formatter-func |
    
    이벤트 이름과 알림 제목의 End는 작업이 끝났다는 의미이며, 성공을 뜻하지는 않으므로 lifecycleState로 실패 여부를 구분한다.
    
3. Create Rule을 클릭한다.
4. 생성된 Rule의 상태가 Active인지 확인하고, Conditions 탭에서 이벤트 유형 2개와 속성 1개를 확인한다.
    
    ![image.png](figure-31.png)
    
5. Actions 탭에서 Functions Action 1개가 Enabled 상태인지 확인한다. Slack Topic은 Function이 발행하므로 여기에 추가하지 않는다.
    
    ![image.png](figure-32.png)
    

> [!NOTE] Events Rule 생성 시 참고 사항
> - 적용 범위: Rule은 생성한 Compartment와 그 하위 Compartment의 이벤트를 감지한다. 여러 Compartment를 함께 감시하려면 상위 또는 Root Compartment에 생성한다.
> - 기존 알림 Rule이 있는 경우: 같은 이벤트를 Notifications로 직접 보내는 Rule이 있으면 원본 JSON도 함께 수신된다. 새 알림을 확인한 뒤 기존 Rule의 해당 Action을 비활성화한다.

#### 4.2.2. DBCS 백업 실패 알림 확인

실제 DBCS 백업 실패 시 Slack으로 수신한 알림이다.

![image.png](figure-02.png)

#### 4.2.3. 다른 이벤트 알림 확인 (선택)

동일한 Function으로 다른 서비스의 이벤트와 일반 이벤트도 수신되는지 확인한다.

| 이벤트 | Event type | Attribute | 알림 내용 설명 |
| --- | --- | --- | --- |
| Object Storage Bucket 생성 | com.oraclecloud.objectstorage.createbucket | - | Resource에 생성한 Bucket 이름이 표시된다. Public Access Type이 NoPublicAccess이면 외부에 공개되지 않은 Bucket이다. |
| Compute 강제 재부팅 | com.oraclecloud.computeapi.instanceaction.end | instanceActionType = reset | Instance Action Type이 reset이다. OS 종료 절차 없이 전원을 즉시 껐다가 켠 경우이다. |
| Compute 정상 재부팅 | com.oraclecloud.computeapi.instanceaction.end | instanceActionType = softreset | Instance Action Type이 softreset이다. OS에 종료 신호를 보내 정상 종료한 뒤 다시 시작한 경우이다. |

위 이벤트에는 심각도와 상태 값이 없으므로 제목에 일반 알림 아이콘(🔔)이 표시된다. Compute의 시작·중지·재부팅은 Event type이 같으므로 Attribute로 구분한다.

![image.png](figure-33.png)

![image.png](figure-34.png)

![image.png](figure-35.png)

> [!NOTE]
> 다른 OCI 서비스의 이벤트를 추가할 때도 Events Rule만 새로 만들고 동일한 Function을 Action으로 선택한다. Function 코드는 수정하지 않는다.

공식 문서: [Creating Events Rule](https://docs.oracle.com/en-us/iaas/Content/Events/Task/create-events-rule.htm) · [Matching Event Filters](https://docs.oracle.com/en-us/iaas/Content/Events/Concepts/filterevents.htm) · [Base Database Service Event Types](https://docs.oracle.com/en/cloud/paas/base-database/guide/event-types.html)

### 4.3 문제 발생 시 확인 사항

알림이 오지 않으면 3.8에서 활성화한 Function Invocation Logs를 먼저 확인한다.

| 증상 | 우선 확인 |
| --- | --- |
| 502 (FunctionInvokeExecutionFailed) 또는 권한 오류(401/404) | 로그의 Publish failed 항목에서 error, status, code 확인. status=404이면 Dynamic Group의 Function OCID, IAM Policy 및 Topic OCID, error=KeyError이면 Configuration 누락. Function을 새로 만들면 OCID가 바뀌므로 Dynamic Group도 수정 |
| Function이 호출되지 않음 | Events Rule의 상태, 조건, Compartment 및 Action |
| Connection Timeout | SGW, Route Table, NSG, Topic endpoint, DNS |
| Archive 생성/업로드 실패 | ZIP 크기 제한, 최상위 function/ 및 python/ 구조, Object Storage 선택 시 Archive 읽기 IAM 정책 |
| ModuleNotFoundError / Runtime 오류 | OCI SDK 패키징, func.handler, Python 3.12 및 Linux x86_64 호환성, Memory |
| 메시지 미수신 | Topic/Subscription Active, 발행/전달 지표 |
| 중복 수신 또는 원본 JSON 수신 | 같은 조건의 다른 Rule이나 Topic으로 직접 보내는 Notifications Action이 있는지 확인 |

> [!NOTE] 운영 시 고려 사항
> - **Runtime 지원 기간:** Deprecated(python312.ol9은 2027-04-30 예정) 이후에도 기존 Function은 계속 호출되지만 보안 패치와 기술 지원이 중단된다. 약 6개월 뒤로 계획된 Decommission 이후에는 지원되는 Runtime으로 변경하는 것 외의 수정이 불가능하므로, 그 전에 새 Runtime으로 전환하고 4.1로 검증한다.
> - **Runtime 패치와 OCI SDK:** Function update 모드에서는 Function을 수정할 때만 Runtime 패치가 적용되고, ZIP에 포함된 OCI SDK는 자동으로 갱신되지 않는다. 정기적으로 `build/archive/python` 디렉터리를 삭제하고 기존 ZIP의 이름을 바꾼 뒤, 3.5.2를 다시 수행하여 새 ZIP을 배포한다.
> - **알림 장애 감지:** Function이 실패하면 알림이 오지 않으므로 장애를 알아채기 어렵다. Function 오류 지표에 Alarm을 설정하고, 이 Slack Topic과 다른 경로(예: Email)로 수신한다.
> - **Slack Webhook 관리:** Webhook URL은 외부에 노출되지 않도록 관리한다. URL이 변경되거나 폐기되면 새 URL로 Subscription을 다시 생성하고 승인한다.
> - **민감정보 및 로그:** 민감정보 필터는 필드 이름과 값의 패턴을 기준으로 동작하므로, 이벤트를 추가할 때마다 노출 항목을 확인한다. 로그에는 Event ID와 발행 결과만 남기며 원본 JSON은 기록하지 않는다.
>
> 공식 문서: [Runtime 지원 및 Deprecated 정책](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-updating.htm)

> [!NOTE] 운영 참고 — 코드 변경 시
> Function을 새로 만들지 않고 소스만 교체한다. IAM Policy와 Configuration은 변경하지 않는다.
>
> 1. 수정한 `func.py`를 업로드하여 `build/archive/function/func.py`를 교체하고, 기존 ZIP은 원복용으로 이름을 바꿔 보관한 뒤 3.5.2의 zip 명령으로 새 ZIP을 생성한다.
> 2. Functions Application → Functions → 기존 Function의 Actions → Edit → Change source code → Upload from your device에서 새 ZIP을 업로드하고 Save changes를 클릭한다.
> 3. Function 상태가 Active인지 확인하고 4.1 수동 검증을 다시 실행한다.
>
> [공식 문서 — Updating Code-only Functions](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-updating.htm)

---

## 참고 자료

- [OCI Events 개요](https://docs.oracle.com/en-us/iaas/Content/Events/Concepts/eventsoverview.htm)
- [OCI Functions 개요](https://docs.oracle.com/en-us/iaas/Content/Functions/Concepts/functionsoverview.htm)
- [OCI Notifications 개요](https://docs.oracle.com/en-us/iaas/Content/Notification/Concepts/notificationoverview.htm)
- [OCI Event Message 구조](https://docs.oracle.com/en-us/iaas/Content/Events/Reference/eventenvelopereference.htm)
- [Code-only Functions 개요](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functions-codeonly-about.htm)
- [Code-only Functions 릴리스 노트 (2026-09-24)](https://docs.oracle.com/en-us/iaas/releasenotes/functions/functions-code-only-functions.htm)
