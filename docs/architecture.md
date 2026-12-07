# 참조 아키텍처 도식

## 참조 아키텍처 (Amazon EKS)

```mermaid
flowchart LR
    User["사용자"]
    DNS["Route 53"]
    CDN["CloudFront"]
    S3["S3 버킷"]
    EKS["EKS Control Plane"]

    subgraph VPC["VPC"]
        subgraph Public["퍼블릭 서브넷"]
            ALB["Application Load Balancer"]
        end

        subgraph Private["프라이빗 애플리케이션 서브넷"]
            subgraph K8S["Kubernetes 워크로드"]
                Controller["AWS Load Balancer Controller"]
                Ingress["Ingress"]
                Service["Service · ClusterIP"]
                Deployment["Deployment · replicas: 2"]

                subgraph NodeA["EC2 Worker Node A"]
                    PodA["Web Pod A"]
                end

                subgraph NodeB["EC2 Worker Node B"]
                    PodB["Web Pod B"]
                end
            end
        end

        subgraph DB["프라이빗 DB 서브넷"]
            Primary["RDS 주 DB"]
            Standby["RDS 대기 DB"]
        end
    end

    User -->|"DNS 조회"| DNS
    User -->|"정적 파일 요청"| CDN
    CDN -->|"정적 파일 조회"| S3
    User -->|"HTTPS 요청"| ALB

    EKS -.->|"노드 관리"| NodeA
    EKS -.->|"노드 관리"| NodeB
    Controller -.->|"Ingress 감시"| Ingress
    Controller -.->|"ALB 및 대상 그룹 구성"| ALB
    Ingress -.->|"백엔드 라우팅 정의"| Service
    Service -.->|"대상 Pod 선택"| PodA
    Service -.->|"대상 Pod 선택"| PodB
    Deployment -.->|"ReplicaSet을 통한 관리"| PodA
    Deployment -.->|"ReplicaSet을 통한 관리"| PodB

    ALB -->|"HTTP/S 요청 · IP target"| PodA
    ALB -->|"HTTP/S 요청 · IP target"| PodB
    PodA -->|"읽기·쓰기"| Primary
    PodB -->|"읽기·쓰기"| Primary
    Primary -.->|"동기 복제"| Standby
```

## 설계 기준

- EKS 관리형 컨트롤 플레인과 EC2 워커 노드를 사용한다.
- AWS Load Balancer Controller와 Ingress의 IP target 모드를 사용하여 ALB가 Pod IP로 직접 요청을 전달한다. ClusterIP Service는 백엔드 선택을 위한 논리적 리소스이며 실제 요청 경로에 별도 홉으로 표시하지 않는다.
- Deployment는 두 개의 복제본을 유지한다. 서로 다른 노드 및 가용 영역 배치는 topology spread constraints 또는 pod anti-affinity로 설정한다.
- 퍼블릭, 애플리케이션, DB 서브넷은 각각 여러 가용 영역에 구성하며 RDS는 Multi-AZ DB 인스턴스 배포를 가정한다.
- 실선은 요청 및 데이터 접근, 점선은 관리·논리적 연결 및 DB 복제를 나타낸다.
