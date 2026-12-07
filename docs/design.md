# 쇼핑몰 주문 웹 서비스 — 단계별 AWS 설계 초안

- 리전: 서울 (ap-northeast-2)
- 범위: 사용자 1명에서 1,000명으로 성장하는 주문 웹 서비스
- 상태: 초안

사용자 수는 서비스 이용 규모를 나타내며 동시 접속자 수나 RPS와 동일하지 않다. 인스턴스 사양, 목표 응답 시간, RTO/RPO는 부하 테스트 및 서비스 요구사항을 바탕으로 확정한다. 이번 문서는 EC2 기반 설계이며 EKS는 범위에서 제외한다.

## 1. 사용자 1명 단계

### 1.1 병목과 장애 범위

- EC2 한 대가 웹/API 요청을 처리하므로 CPU, 메모리, 네트워크 및 배포 중단이 병목 또는 단일 장애점이 된다.
- RDS Single-AZ의 DB 연결 수, CPU, 디스크 I/O 및 주문 트랜잭션 잠금이 병목이 될 수 있다.
- EC2 또는 RDS 장애, 해당 AZ 장애 시 주문 서비스 전체가 중단될 수 있다. 백업은 가용성을 대체하지 않는다.

### 1.2 AWS 구성

- Route 53 DNS, 퍼블릭 서브넷의 EC2 한 대(HTTPS 종료 및 웹/API), 프라이빗 DB 서브넷의 RDS Single-AZ.
- RDS DB subnet group은 다른 AZ의 프라이빗 DB 서브넷도 포함하되 실제 DB 인스턴스는 한 AZ에만 배치한다.
- EC2 보안 그룹은 HTTPS만 공개하고 DB는 EC2 보안 그룹에서만 접근하도록 제한한다. 인터넷 게이트웨이와 퍼블릭 IP를 사용한다.
- RDS 자동 백업 및 복구 테스트, CloudWatch 로그·지표·알람, EC2 OS 패치를 적용한다.
- 주문 데이터는 DB에 저장하고 주문 요청의 중복 처리 방지를 위한 멱등성 키와 트랜잭션을 고려한다.

### 1.3 개선되는 기둥과 비용·운영 부담

AWS Well-Architected Framework 기준:

| 기둥 | 효과 및 트레이드오프 |
|---|---|
| 비용 최적화 | 최소 인스턴스 구성으로 고정비 절감 |
| 운영 우수성 | 관리 대상이 적지만 장애 복구와 배포는 수동 중심 |
| 보안 | DB 비공개 및 접근 제한, EC2 패치와 TLS 인증서 관리 필요 |
| 신뢰성 | RDS 백업으로 복구 가능성을 확보하나 자동 AZ 장애 조치 없음 |
| 성능 효율성 | 소규모 부하에 적합하나 수평 확장 및 장애 여유 없음 |
| 지속 가능성 | 초기 과잉 프로비저닝 방지 |

비용: EC2, EBS, 퍼블릭 IPv4, RDS, 스토리지·백업, DNS, 로그 및 데이터 전송 비용. 운영: 패치, 인증서 갱신, 모니터링, 백업 복원, 장애 복구.

### 1.4 Mermaid 도식

```mermaid
flowchart LR
    U["사용자"]
    DNS["Route 53"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    WEB["EC2 웹/API 서버"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    DB["RDS Single-AZ"]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    EMPTY["DB subnet group용 서브넷"]
                end
            end
        end
    end
    U -->|DNS 조회| DNS
    U -->|HTTPS 요청| IGW
    IGW -->|HTTPS 전달| WEB
    WEB -->|읽기·쓰기| DB
```

### 1.5 draw.io 고도화

AWS Cloud > 서울 리전 > VPC > AZ A/B > 퍼블릭·프라이빗 DB 서브넷 경계, 사용자·Route 53(리전 외부)·IGW·EC2·RDS·DB subnet group용 서브넷을 표시한다.

## 2. 사용자 1,000명 단계

### 2.1 병목과 장애 범위

- 단일 웹 서버의 처리량과 배포 중단 문제를 ALB 및 두 AZ의 웹 서버로 완화한다.
- 한 웹 서버 또는 AZ 장애 시 정상 AZ로 요청을 전달한다. 남은 서버 한 대가 피크 부하를 감당할 수 있는지 검증한다.
- RDS Multi-AZ DB instance의 자동 장애 조치로 주 DB 또는 AZ 장애의 영향을 줄인다. 장애 조치 중 일시적인 연결 실패 및 요청 중단은 발생할 수 있다.
- 주 DB는 여전히 읽기·쓰기 병목이며 대기 DB는 읽기 확장용이 아니다. 리전 장애, 논리적 데이터 손상, 공통 애플리케이션 오류는 여전히 전체 서비스에 영향을 줄 수 있다.

### 2.2 변경할 AWS 구성

- 두 AZ의 퍼블릭 서브넷에 걸친 인터넷 공개 ALB 한 개를 도입한다. ACM 인증서로 HTTPS를 종료하고 대상 그룹 헬스 체크로 정상 EC2에 요청을 분산한다.
- 각 AZ의 프라이빗 애플리케이션 서브넷에 EC2 웹 서버 한 대씩 배치한다. Auto Scaling Group의 최소/희망 용량은 2대로 설정하고 최대 용량은 부하 테스트로 결정한다.
- 애플리케이션은 무상태로 운영하며 로컬 세션에 의존하지 않는다. 주문 멱등성, 트랜잭션, DB 연결 재시도를 적용한다.
- RDS를 두 AZ에 걸친 Multi-AZ DB instance(주 DB 1개 + 동기 복제 대기 DB 1개)로 전환한다. 애플리케이션은 RDS 엔드포인트로만 접근한다.
- 보안 그룹은 인터넷 → ALB HTTPS, ALB → EC2 애플리케이션 포트, EC2 → RDS DB 포트로 제한한다.
- 프라이빗 EC2의 외부 통신이 필요한 경우 AZ별 NAT Gateway 또는 필요한 VPC endpoint를 검토한다. 단일 NAT 의존성을 피한다.
- CloudWatch로 ALB 응답 시간·5xx·정상 대상 수, EC2 CPU·메모리, RDS 연결·CPU·I/O를 관측하고 장애 조치 및 백업 복원을 시험한다.

### 2.3 개선되는 기둥과 비용·운영 부담

| 기둥 | 개선 및 트레이드오프 |
|---|---|
| 신뢰성 | 웹 계층 단일 장애점 완화, AZ 장애 격리, RDS 자동 장애 조치 |
| 성능 효율성 | 웹 요청 수평 분산 및 확장 가능, DB 처리량은 별도 검증 필요 |
| 보안 | 웹 서버 비공개, ALB에서 TLS 종료, 계층별 접근 제한 |
| 운영 우수성 | 헬스 체크 및 자동 인스턴스 교체, 배포·알람·장애 조치 검증 부담 증가 |
| 비용 최적화 | 부하 기반 확장 가능하지만 최소 2대 및 대기 DB의 상시 비용 증가 |
| 지속 가능성 | 수요 기반 확장으로 유휴 용량을 줄일 수 있으나 이중화 자원 증가 |

추가 비용: ALB 시간·LCU, EC2/EBS 추가 1대, RDS Multi-AZ 대기 인스턴스 및 관련 스토리지·I/O, NAT 또는 VPC endpoint(선택), 데이터 전송 및 로그 비용. 실제 금액은 사양과 트래픽이 확정된 후 산정한다.

운영 부담: 대상 그룹 헬스 체크, 무상태화, 롤링 배포, 두 AZ 네트워크 및 보안 그룹 관리, DB 장애 조치·재연결 테스트, 용량 및 비용 모니터링.

### 2.4 Mermaid 도식

```mermaid
flowchart LR
    U["사용자"]
    DNS["Route 53"]
    subgraph REGION["서울 리전 ap-northeast-2"]
        subgraph VPC["VPC"]
            ALB["ALB 1개 - 퍼블릭 서브넷 A/B 연결"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    LA["ALB 노드 A"]
                end
                subgraph APPA["프라이빗 앱 서브넷 A"]
                    WA["EC2 웹/API A"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    PRIMARY["RDS 주 DB"]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph PUBB["퍼블릭 서브넷 B"]
                    LB["ALB 노드 B"]
                end
                subgraph APPB["프라이빗 앱 서브넷 B"]
                    WB["EC2 웹/API B"]
                end
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    STANDBY["RDS 대기 DB"]
                end
            end
        end
    end
    U -->|DNS 조회| DNS
    U -->|HTTPS 요청| ALB
    ALB -->|AZ A 요청 전달| LA
    ALB -->|AZ B 요청 전달| LB
    LA -->|트래픽 분산| WA
    LA -->|교차 AZ 분산| WB
    LB -->|교차 AZ 분산| WA
    LB -->|트래픽 분산| WB
    WA -->|읽기·쓰기| PRIMARY
    WB -->|읽기·쓰기| PRIMARY
    PRIMARY -. 동기 복제 .-> STANDBY
```

ALB와 두 노드는 하나의 관리형 ALB를 논리적으로 표현한 것이다. DB 화살표는 정상 상태의 RDS 엔드포인트를 통한 주 DB 접근을 나타낸다. 대기 DB는 읽기 요청을 받지 않으며 장애 조치 시 역할이 변경될 수 있다.

### 2.5 draw.io 고도화

AWS Cloud > 서울 리전 > VPC > AZ A/B > 퍼블릭·프라이빗 앱·프라이빗 DB 서브넷 경계, 사용자·Route 53·IGW·Multi-AZ ALB(단일 리소스)·대상 그룹·EC2 A/B·RDS 주/대기 DB·동기 복제 점선 및 선택적 NAT/endpoint를 표시한다.

## 3. 전환 판단 및 검증

사용자 수만으로 확장 시점을 결정하지 않는다. 피크 RPS, 동시 접속, 주문 처리 지연(p95), 오류율, DB 연결·잠금, CPU·메모리·I/O, 가용성 목표 및 비용을 기준으로 판단한다. 정상 부하, 단일 EC2 장애, AZ 장애 모의 시험, RDS 장애 조치, 주문 중복 방지, 백업 복원 시험을 수행한다.

참고: [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [RDS Multi-AZ DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html).
