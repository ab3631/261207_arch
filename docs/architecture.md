# Kubernetes 적용 참조 아키텍처

이 문서는 AWS EKS와 Kubernetes를 적용한 웹 애플리케이션 참조 아키텍처를 나타냅니다.

## 아키텍처 다이어그램

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[S3 버킷]

    User -->|DNS 조회| Route53
    User -->|정적 콘텐츠 요청| CloudFront
    CloudFront -->|정적 파일 제공| S3

    User -->|HTTPS 요청| ALB

    subgraph VPC[VPC]
        direction LR

        subgraph PublicSubnet[퍼블릭 서브넷]
            ALB[Application Load Balancer]
        end

        subgraph PrivateSubnet[프라이빗 서브넷]
            direction TB

            subgraph EKS[EKS 클러스터]
                direction LR
                ControlPlane[EKS 관리형 컨트롤 플레인]
                LBController[AWS Load Balancer Controller]
                Ingress[Kubernetes Ingress]
                Service[Kubernetes Service<br/>ClusterIP]

                subgraph NodeGroup[프라이빗 Worker Node 그룹]
                    direction TB
                    subgraph PodA[Worker Node A]
                        Pod1[웹 애플리케이션 Pod 1]
                        Pod2[웹 애플리케이션 Pod 2]
                    end
                    subgraph PodB[Worker Node B]
                        Pod3[웹 애플리케이션 Pod 3]
                    end
                    Deployment[Deployment<br/>Replica 관리]
                    HPA[HPA<br/>부하 기반 Pod 자동 확장]
                end

                LBController -.->|Ingress 감시 및 ALB 구성| Ingress
                Ingress -->|라우팅 규칙| Service
                Service -->|트래픽 분산| Pod1
                Service -->|트래픽 분산| Pod2
                Service -->|트래픽 분산| Pod3
                Deployment -->|Pod 생성·롤링 업데이트| Pod1
                Deployment -->|Pod 생성·롤링 업데이트| Pod2
                Deployment -->|Pod 생성·롤링 업데이트| Pod3
                HPA -->|복제본 수 조정| Deployment
            end

            subgraph DataSubnet[데이터 프라이빗 서브넷]
                Primary[(RDS 주 DB)]
                Standby[(RDS 대기 DB)]
            end
        end

        ALB -->|HTTPS 트래픽 전달| Ingress
        Pod1 -->|읽기·쓰기| Primary
        Pod2 -->|읽기·쓰기| Primary
        Pod3 -->|읽기·쓰기| Primary
        Primary -.->|동기 복제| Standby
    end

    ControlPlane -.->|클러스터 및 노드 관리| NodeGroup
```

## 구성 요소 및 요청 흐름

- **DNS 및 정적 콘텐츠**: Route 53이 DNS 조회를 처리하고, 정적 콘텐츠는 CloudFront를 통해 S3에서 전달합니다.
- **진입점**: 퍼블릭 서브넷의 Application Load Balancer(ALB)가 HTTPS 요청을 수신합니다.
- **Kubernetes 진입 및 라우팅**: AWS Load Balancer Controller가 Kubernetes Ingress를 감시해 ALB 구성을 관리합니다. ALB는 Ingress 규칙을 통해 Kubernetes Service로 요청을 전달합니다.
- **애플리케이션 실행**: 프라이빗 서브넷의 EKS Worker Node에서 Deployment가 웹 애플리케이션 Pod를 관리합니다. Service가 Pod들로 트래픽을 분산합니다.
- **자동 확장**: HPA(Horizontal Pod Autoscaler)가 관측된 리소스 사용량 등 설정된 메트릭에 따라 Deployment의 Pod 복제본 수를 조정합니다. 메트릭 수집 구성과 클러스터 용량이 함께 준비되어야 합니다.
- **데이터 계층**: Pod는 데이터 프라이빗 서브넷의 RDS 주 DB에 읽기·쓰기 요청을 수행하고, 주 DB는 대기 DB로 동기 복제합니다.
- **클러스터 관리**: EKS 관리형 컨트롤 플레인은 Kubernetes API와 클러스터 상태를 관리합니다. Worker Node는 프라이빗 서브넷에서 실행됩니다.

## 설계 참고 사항

- 다이어그램은 논리적 참조 구조입니다. 실제 배포 시에는 다중 가용 영역에 서브넷과 Worker Node를 분산하는 구성을 권장합니다.
- ALB의 Ingress 연동에는 AWS Load Balancer Controller의 설치·IAM 권한·서브넷 태그 구성이 필요합니다.
- HPA 동작을 위해 Metrics Server 또는 호환 메트릭 파이프라인을 구성하고, 노드 용량 부족에 대비한 노드 자동 확장도 별도로 검토해야 합니다.
- RDS 동기 복제 방식과 가용성 옵션은 선택한 RDS 엔진 및 배포 옵션에 맞춰 확정해야 합니다.
