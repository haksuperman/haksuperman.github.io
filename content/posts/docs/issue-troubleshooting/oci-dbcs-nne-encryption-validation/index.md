---
title: "OCI DBCS NNE(Native Network Encryption) 강제 설정 완화 및 검증"
date: "2026-11-29T21:00:00+09:00"
draft: false
collection: docs
docCategory: issue-troubleshooting
tags: ["OCI", "Oracle Database", "DBCS", "NNE"]
---

{{< callout type="info" >}}
**가이드 적용 기준**

- **검증 환경:** OCI DBCS Oracle Database 19c (Single Node / Dedicated Server TCP)
- **적용 유의사항:** 평문 연결을 허용하는 설정 변경이므로 보안 승인된 테스트 환경에서 우선 수행한다.
{{< /callout >}}

## 1. 개요 및 발생 원인

OCI DBCS는 Oracle NNE(Native Network Encryption)를 통해 DB 서버와 클라이언트 간 네트워크 통신을 암호화할 수 있다. OCI의 DCS Agent는 DB Home 생성 시 기본적으로 `SQLNET.ENCRYPTION_SERVER=REQUIRED`를 구성한다. 실제 적용값은 대상 DB Home의 `sqlnet.ora` 파일에서 확인한다.

참고: [Oracle Base Database Service — Security Guide (dbcli NetSecurity)](https://docs.oracle.com/en/cloud/paas/base-database/guide/security-guide.html)

써드파티 서버 접근 제어 솔루션(ChakraMax) 도입 시 암호화된 통신 패킷으로 인해 다음과 같은 현상이 발생할 수 있다. (솔루션 업체 확인 사항)

- DB 접속 세션 정보 미수집
- SQL 쿼리 로깅 누락

이에 따라 OCI DBCS의 NNE 강제 설정을 완화하여 비암호화 연결을 허용한다.

본 가이드에서는 OCI DBCS 서버 측 설정 변경 및 NNE 적용 상태 검증을 다루며, 데이터 무결성 검사, TDE 및 TCPS/TLS 설정은 기존 상태를 유지한다.

## 2. 조치 방안 및 설정값 비교

### 서버 및 클라이언트 조치 구분

솔루션 업체가 안내한 설정 변경 및 담당 범위는 다음과 같다.

| 구분 | 조치 위치 | 조치 내용 | 수행 담당 |
| --- | --- | --- | --- |
| **서버 측** | OCI DBCS의 sqlnet.ora | **SQLNET.ENCRYPTION_SERVER: REQUIRED → ACCEPTED** | OCI DBCS 관리자 |
| 클라이언트 측 | 접속 PC의 sqlnet.ora 또는 접속 드라이버 | SQLNET.ENCRYPTION_CLIENT: ACCEPTED 또는 미설정 | 클라이언트 및 접근 제어 솔루션 담당자 |

### OCI DBCS 서버 측 변경 대상

실제 테스트 환경에서 변경한 DB Home의 `sqlnet.ora` 설정값은 다음과 같다.

| 파라미터 | 변경 전 | 변경 후 | 변경 여부 |
| --- | --- | --- | --- |
| **SQLNET.ENCRYPTION_SERVER** | REQUIRED | **ACCEPTED** | **변경** |
| SQLNET.ENCRYPTION_CLIENT | REQUIRED | REQUIRED | 유지 |
| SQLNET.CRYPTO_CHECKSUM_SERVER | REQUIRED | REQUIRED | 유지 |
| SQLNET.CRYPTO_CHECKSUM_CLIENT | REQUIRED | REQUIRED | 유지 |

DB 서버의 `SQLNET.ENCRYPTION_CLIENT`는 DB Link 등 DB 서버가 클라이언트 역할을 하는 발신 연결에 적용되는 설정이므로 변경하지 않는다. 암호화 및 무결성 검사 알고리즘 목록 등 나머지 설정도 유지한다.

### 클라이언트 측 조치 (참고)

NNE 암호화로 인한 데이터 수집 누락 문제에 대응하려면 서버 측 설정 변경과 함께 실제 DB 접속 클라이언트의 암호화 설정도 확인하고, 필요한 경우 변경해야 한다.

- Oracle Client 또는 Instant Client의 sqlnet.ora:
    
    ```
    SQLNET.ENCRYPTION_CLIENT = ACCEPTED
    ```
    
- JDBC Thin 드라이버 연결 속성:
    
    ```
    oracle.net.encryption_client=ACCEPTED
    ```
    

이미 기본값인 ACCEPTED를 사용하고 있다면 추가 변경은 불필요하다.

{{< callout type="info" >}}
**조치 범위 안내**

본 문서에서는 OCI DBCS 서버 측 설정 변경 및 검증을 다루며, 접근 제어 솔루션 측 설정 변경 및 데이터 수집 검증은 다루지 않는다. 
{{< /callout >}}

### Oracle NNE 암호화 협상 방식

| 설정 조합 | 클라이언트 측 REJECTED | **클라이언트 측 ACCEPTED** | 클라이언트 측 REQUESTED | 클라이언트 측 REQUIRED |
| --- | --- | --- | --- | --- |
| 서버 측 REJECTED | OFF | OFF | OFF | 접속 실패 |
| **서버 측 ACCEPTED** | OFF | **OFF** | ON | ON |
| 서버 측 REQUESTED | OFF | ON | ON | ON |
| 서버 측 REQUIRED | 접속 실패 | ON | ON | ON |

ON은 공통 암호화 알고리즘이 존재하는 경우를 전제로 한다. REQUIRED 상태에서 공통 알고리즘이 없으면 연결이 실패할 수 있다.

참고: [Oracle Database 19c Security Guide — About Negotiating Encryption and Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuration-data-encryption-and-integrity.html)

- REJECTED: 암호화를 허용하지 않음. 상대가 REQUIRED이면 접속 실패.
- ACCEPTED: 상대방이 요청하거나 강제하는 경우 암호화를 허용함.
- REQUESTED: 상대방이 허용하면 암호화를 적용함.
- REQUIRED: 암호화가 성립해야 접속 가능.

{{< callout type="info" >}}
**ACCEPTED 설정의 의미**

ACCEPTED는 NNE를 전면 비활성화하는 설정이 아니라 암호화 강제를 완화하여 비암호화 연결을 허용하는 설정이다.

**서버와 클라이언트가 모두 ACCEPTED이면 NNE가 적용되지 않는다.** 클라이언트가 REQUIRED 또는 REQUESTED이면 암호화가 계속 적용될 수 있다.
{{< /callout >}}

기존 참고 문서: [DBCS Oracle Native Network Encryption ](https://app.notion.com/p/DBCS-Oracle-Native-Network-Encryption-dd49263dda2e82a9a0db01f6f1523000?pvs=21)

기존 문서는 암호화 및 무결성 검사 파라미터를 REJECTED로 변경하는 방법을 다루지만, 본 가이드는 변경 범위를 최소화하기 위해 서버 측 암호화 강제 설정만 완화한다.

## 3. OCI DBCS 설정 변경 절차

{{< callout type="info" >}}
RAC 환경에서는 대상 노드별 설정을 확인한다. 공유 DB Home을 사용하는 경우 다른 DB/PDB의 접속에도 영향을 줄 수 있으므로 변경 범위를 확인한다.
{{< /callout >}}

### Step 1. DB 서버 접속 및 환경 확인

```bash
ssh opc@<DBCS_PRIVATE_IP>
sudo su - oracle
echo "$ORACLE_SID"
echo "$ORACLE_HOME"
echo "$TNS_ADMIN"
```

![image.png](nne-01.png)

환경이 설정되지 않았거나 다른 DB를 가리키면 대상 SID로 oraenv를 실행한다.

```bash
. oraenv
```

### Step 2. 실제 sqlnet.ora 경로 확인

```bash
ls -l "$ORACLE_HOME/network/admin/sqlnet.ora"
echo "$TNS_ADMIN"
"$ORACLE_HOME/bin/orabasehome"
```

일반 경로는 $ORACLE_HOME/network/admin/sqlnet.ora이며, TNS_ADMIN이 설정되어 있으면 해당 경로를 우선 확인한다. 
Read-only Oracle Home에서는 orabasehome 결과의 network/admin 디렉터리도 확인한다. 
DB 서비스 프로세스에 별도 환경 설정이 있는지 점검하고 IFILE 및 심볼릭 링크도 확인한다. 
Grid Home 설정과 DB Home 설정을 혼동하지 않도록 한다.

![image.png](nne-02.png)

```bash
# 실제 DB Home의 파일 경로로 지정 (예시)
SQLNET_FILE="$ORACLE_HOME/network/admin/sqlnet.ora"
ls -l "$SQLNET_FILE"
readlink -f "$SQLNET_FILE"
grep -Ein 'ENCRYPTION|CRYPTO_CHECKSUM|IFILE' "$SQLNET_FILE"
```

이하 SQLNET_FILE은 확인된 실제 설정 파일 경로를 사용한다. 파일이 심볼릭 링크이면 실제 대상 경로를 지정한다.

![image.png](nne-03.png)

### Step 3. 설정 백업

```bash
BACKUP="${SQLNET_FILE}".bak_$(date +%Y%m%d_%H%M%S)
cp -p "$SQLNET_FILE" "$BACKUP"
ls -l "$SQLNET_FILE" "$BACKUP"
echo "$BACKUP"
```

![image.png](nne-04.png)

백업 파일의 절대 경로를 작업 기록에 남긴다.

### Step 4. 암호화 강제 완화

```bash
vi "$SQLNET_FILE"
```

- 변경 전:
    
    ```
    SQLNET.ENCRYPTION_SERVER = REQUIRED
    ```
    
- 변경 후:
    
    ```
    SQLNET.ENCRYPTION_SERVER = ACCEPTED
    ```
    
    ![image.png](nne-05.png)
    

변경 전·후 파일을 비교하여 SQLNET.ENCRYPTION_SERVER만 변경되었는지 확인한다.

```bash
diff -u "$BACKUP" "$SQLNET_FILE"
grep -Ein 'ENCRYPTION|CRYPTO_CHECKSUM' "$SQLNET_FILE"
```

{{< callout type="warning" >}}
**설정 원복이 필요한 경우 (Rollback)**

```bash
cp -p "$BACKUP" "$SQLNET_FILE"
diff -u "$BACKUP" "$SQLNET_FILE"
```

원복된 정책 역시 신규 DB 연결에서 확인한다. 테스트 중 생성된 비암호화 연결은 종료한다.
{{< /callout >}}

## 4. OCI DB 측 검증

### 4.1. 별도 SSH 세션을 이용한 DBCS 내부 TCP 접속 테스트

외부 PC 없이 OCI DBCS 관리자 관점에서 서버 측 NNE 강제 해제 여부를 확인하는 방법이다. 
DB 서버의 SQLNET.ENCRYPTION_CLIENT=REQUIRED 설정을 그대로 유지하면서, 신규 SSH 세션에서 실행할 SQL*Plus에만 별도의 클라이언트 설정을 적용한다.

{{< callout type="info" >}}
SSH 접속 자체와 DB 접속은 별개이다.

sqlplus / as sysdba 방식의 로컬 접속은 검증 대상이 아니므로 반드시 Listener를 통한 신규 TCP 연결을 생성한다.
{{< /callout >}}

**1) 별도 SSH 세션 접속 및 임시 Oracle Client 설정 생성**

```bash
sudo su - oracle

TEST_TNS=$(mktemp -d /tmp/nne_test.XXXXXX)

cat > "$TEST_TNS/sqlnet.ora" <<'EOF'
NAMES.DIRECTORY_PATH=(TNSNAMES,EZCONNECT)
SQLNET.ENCRYPTION_CLIENT=ACCEPTED
SQLNET.CRYPTO_CHECKSUM_CLIENT=ACCEPTED
EOF
```

![image.png](nne-06.png)

TNS_ADMIN은 테스트용 SQL*Plus 프로세스에만 지정한다. DB Home의 기존 sqlnet.ora는 추가로 수정하지 않는다.

**2) Listener 및 서비스명 확인**

```bash
lsnrctl status
```

![image.png](nne-07.png)

TCP 접속 포트와 READY 상태의 DB 서비스명을 확인한다. TCPS 포트는 TLS 암호화가 별도로 적용되므로 이번 검증에 사용하지 않는다.

실제 테스트 환경 예시:

| 항목 | 확인값 |
| --- | --- |
| DB 서버 | haksu-dbcs |
| Oracle Database | 19c Standard Edition 2 (19.31.0.0.0) |
| ORACLE_SID | haksudb |
| ORACLE_HOME | /u01/app/oracle/product/19.0.0/dbhome_1 |
| TCP 접속 주소 | 10.0.2.11:1521 |
| 서비스명 | `haksudb_cj8_icn.haksudbsb.haksuvcn.oraclevcn.com` |

**3) 임시 tnsnames.ora 생성**

```bash
cat > "$TEST_TNS/tnsnames.ora" <<'EOF'
NNE_TEST =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 10.0.2.11)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = haksudb_cj8_icn.haksudbsb.haksuvcn.oraclevcn.com)
    )
  )
EOF
```

![image.png](nne-08.png)

HOST, PORT 및 SERVICE_NAME을 대상 DB 정보에 맞게 변경한다.

**4) 신규 TCP 연결 생성**

```bash
TNS_ADMIN="$TEST_TNS" sqlplus system@NNE_TEST
```

![image.png](nne-09.png)

SYSTEM 또는 검증에 필요한 조회 권한을 가진 테스트 계정으로 접속한다. 비밀번호는 프롬프트에서 입력한다.

{{< callout type="warning" >}}
신규 연결은 성공하였다. ORA-28002는 계정 비밀번호 만료 임박 경고로 NNE 설정 변경과는 무관하다. 
접속 성공만으로 NNE 해제 여부를 판단할 수 없으므로 다음 단계에서 Oracle 공식 판정 기준과 실제 조회 결과를 비교한다.
{{< /callout >}}

**5) 신규 세션의 접속 프로토콜 및 암호화 상태 확인**

신규 TCP 세션에서 아래 SQL을 실행하여 실제 접속 프로토콜과 네트워크 보안 서비스 배너를 조회한다. Oracle 19c의 [V$SESSION_CONNECT_INFO](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION_CONNECT_INFO.html)는 현재 로그인한 세션의 네트워크 연결 정보를 제공하며, NETWORK_SERVICE_BANNER는 Oracle Net 서비스별 배너를 한 행씩 반환한다.

```sql
SET LINESIZE 200
SET PAGESIZE 100
COLUMN NETWORK_SERVICE_BANNER FORMAT A120

SELECT SYS_CONTEXT('USERENV', 'NETWORK_PROTOCOL') AS PROTOCOL
FROM DUAL;

SELECT NETWORK_SERVICE_BANNER
FROM V$SESSION_CONNECT_INFO
WHERE SID = SYS_CONTEXT('USERENV', 'SID');
```

![image.png](nne-10.png)

**Oracle 공식 문서 기반 검증 결과**

| 검증 항목 | 공식 문서 기반 판정 기준 | 실제 조회 결과 | 판정 | 공식 문서 |
| --- | --- | --- | --- | --- |
| 접속 프로토콜 | NETWORK_PROTOCOL=tcp이면 TCP 연결임을 확인 | tcp / TCP/IP NT Protocol Adapter | 충족 | [Oracle 19c — SYS_CONTEXT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html) |
| 일반 암호화 서비스 배너 | Encryption service 배너는 NNE 미적용 연결에서도 표시되므로 단독으로 암호화 여부를 판단하지 않음 | Encryption service for Linux | 정상 | [Oracle 26ai — Troubleshooting the Native Network Encryption Configuration](https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/configuration-data-encryption-and-integrity.html) |
| NNE 암호화 미적용 | 실제 암호화 알고리즘의 Encryption service adapter 배너 미표시. 서버·클라이언트 ACCEPTED 조합은 OFF | AES128/192/256 배너 모두 없음 | 충족 — NNE OFF | [Oracle 26ai — Troubleshooting NNE](https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/configuration-data-encryption-and-integrity.html) / [Oracle 19c — About Negotiating Encryption and Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuration-data-encryption-and-integrity.html) |
| 무결성 검사 유지 | 실제 무결성 알고리즘의 Crypto-checksumming service adapter 배너 표시. 서버 REQUIRED / 클라이언트 ACCEPTED 조합은 공통 알고리즘이 있을 때 ON | SHA256 Crypto-checksumming service adapter for Linux | 충족 — 무결성 ON | [Oracle — Verifying the use of Native Encryption and Integrity (Classic Cloud Service)](https://docs.oracle.com/en/cloud/paas/database-dbaas-cloud/csdbi/use-network-encryption-and-integrity.html) / [Oracle 19c — About Negotiating Encryption and Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuration-data-encryption-and-integrity.html) |

Oracle 26ai Security Guide 및 Classic Cloud Service 문서는 배너 판독 기준의 참고 자료이며, 설정 협상 결과는 테스트 대상 버전인 Oracle 19c 공식 문서를 기준으로 확인하였다.

{{< callout type="info" >}}
최종 검증 결과: 
공식 문서의 배너 판별 기준과 19c 협상 결과를 실제 SQL 조회 결과에 대조한 결과, 양측 암호화 설정이 ACCEPTED인 해당 신규 TCP 세션에서 Oracle NNE가 미적용되었음을 확인하였다. 
SHA256 무결성 검사는 유지된다. 따라서 OCI DBCS 서버 측 암호화 강제 완화는 정상 반영되었다.

이 결과는 해당 테스트 세션에 한하며, 모든 연결의 암호화 해제 또는 ChakraMax 로깅 정상화까지 입증하지는 않는다.
{{< /callout >}}

{{< callout type="info" >}}
**NNE 암호화 적용 / 미적용 시 배너 차이**

아래 스크린샷은 기존 세션에서 AES256 Encryption service adapter가 표시된 배너 예시이다. 신규 TCP 세션의 조회 결과와 비교하면 다음과 같은 차이가 있다. 동일한 TCP 접속 조건의 변경 전·후 실증 비교는 아니며, NNE 미적용 판정은 앞서 확인한 신규 TCP 세션의 검증 결과를 기준으로 한다.

![image.png](nne-11.png)

| NETWORK_SERVICE_BANNER | NNE 적용 상태 | NNE 미적용 상태 |
| --- | --- | --- |
| Encryption service for Linux | 표시 | 표시 |
| **AES256 Encryption service adapter for Linux** | **표시** | **미표시** |
| Crypto-checksumming service for Linux | 표시 | 표시 |
| SHA256 Crypto-checksumming service adapter for Linux | 표시 | 표시 |

**핵심은 AES128, AES192, AES256 등 실제 암호화 알고리즘의 Encryption service adapter 배너가 표시되지 않는다는 점이다.** 일반 Encryption service 배너만 표시되고 설정된 암호화 알고리즘 배너가 없다면 NNE 미적용 상태이며, SHA256 배너는 무결성 검사가 유지됨을 나타낸다.
{{< /callout >}}

**6) 테스트 종료 및 임시 설정 정리**

```sql
EXIT
```

```bash
rm "$TEST_TNS/sqlnet.ora" "$TEST_TNS/tnsnames.ora"
rmdir "$TEST_TNS"
```

기존 DB 서버 설정은 유지한다. 이 테스트는 DBCS 서버의 신규 TCP 연결에서 NNE 협상을 확인하는 것이며, 접근 제어 솔루션의 데이터 수집 여부까지 보장하지 않는다.

### 4.2. 설정 반영 및 재기동 필요 여부

Oracle Database 19c 공식 문서에 따르면 NNE 암호화 알고리즘은 연결 수립 시 sqlnet.ora의 설정을 기반으로 협상되며, Dedicated Server 환경에서는 신규 연결 요청마다 별도의 서버 프로세스가 생성된다.

- [Oracle Database 19c Security Guide — About Activating Encryption and Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuration-data-encryption-and-integrity.html): 연결 수립 시 암호화 알고리즘 선택
- [Oracle Database 19c Net Services Administrator's Guide — Identifying and Accessing the Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/identifying-and-accessing-database.html): 신규 연결별 Dedicated Server Process 생성

위 공식 문서의 동작 원리와 4.1의 실증 결과를 근거로 다음과 같이 적용한다. (공식 문서는 재기동 불필요 여부를 직접 명시하지는 않는다.)

{{< callout type="info" >}}
OCI DBCS의 일반적인 Dedicated Server TCP 접속 환경에서 `SQLNET.ENCRYPTION_SERVER` 변경 사항은 신규 DB 연결부터 적용되므로, **DB Node, DB Instance 및 Listener 재기동 없이 기존 DB 세션을 종료하고 재접속하면 된다.**

※ 연결 풀 사용 시 기존 물리적 연결을 재사용하지 않고 신규 물리적 연결을 생성한다.
{{< /callout >}}

## 5. 추가 트러블슈팅

| 증상 | 확인 사항 |
| --- | --- |
| 변경 후에도 NNE 적용 | 신규 물리적 연결 여부, 실제 sqlnet.ora 경로 및 IFILE 설정, 클라이언트 REQUIRED/REQUESTED 정책, JDBC 드라이버 속성, RAC 노드별 설정 확인 |
| ORA-12650 | 서버와 클라이언트 간 공통 암호화 또는 무결성 알고리즘 확인 |
| ORA-12660 | 서버와 클라이언트 간 암호화 및 무결성 정책의 호환성 확인 |

## 6. 참고 자료

- [Oracle Base Database Service — Security Guide](https://docs.oracle.com/en/cloud/paas/base-database/guide/security-guide.html)
- [Oracle Database 19c — Configuration of Data Encryption and Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuration-data-encryption-and-integrity.html)
- [Oracle Database 19c — Data Encryption and Integrity Parameters](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/data-encryption-and-integrity-parameters.html)
- [Oracle Database 19c — Parameters for the sqlnet.ora File](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)
- [Oracle Database 19c — Configuring the Thin JDBC Client Network](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-thin-jdbc-client-network.html)
- [Oracle Database 19c — V$SESSION_CONNECT_INFO](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION_CONNECT_INFO.html)
- [Oracle Database 19c — SYS_CONTEXT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SYS_CONTEXT.html)
- [Oracle Database 19c — Identifying and Accessing the Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/identifying-and-accessing-database.html)
- [Oracle AI Database 26ai — Configuration of Data Encryption and Integrity (배너 판별 예시)](https://docs.oracle.com/en/database/oracle/oracle-database/26/dbseg/configuration-data-encryption-and-integrity.html)
- [Oracle Database Classic Cloud Service — Using Network Encryption and Integrity (배너 판별 예시)](https://docs.oracle.com/en/cloud/paas/database-dbaas-cloud/csdbi/use-network-encryption-and-integrity.html)