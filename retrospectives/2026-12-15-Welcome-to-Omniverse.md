

# GPU 하나를 확보하기까지 — 나의 첫 Omniverse 개발 환경 구축기

**2026.12.15 | Vancouver, Canada**

## 01. 시작점

디지털 트윈과 OpenUSD, NVIDIA Omniverse를 직접 공부해 보고 싶었다. 하지만 내가 가진 MacBook으로는 NVIDIA GPU 기반의 개발 환경을 구성하기 어려웠다.

AWS에서 제공하는 $100 크레딧을 활용해 클라우드 GPU 환경을 구축하기로 했다. 처음에는 단순히 가상 서버 하나를 생성하고 접속하면 되는 일이라고 생각했다.

결과적으로 원격 데스크톱에 접속하기까지 거의 3주가 걸렸다.

## 02. 시행착오와 해결 과정

| 단계 | 궁금했던 점과 마주한 문제 | 해결 과정 및 배운 점 |
|---|---|---|
| GPU Quota | 왜 GPU 인스턴스를 생성할 수 없을까? | AWS의 GPU 인스턴스 사용 한도가 일반 인스턴스와 별도로 관리된다는 것을 알게 됐다. Oregon 리전에 4 vCPU 할당량을 신청했다. |
| 인스턴스 선정 | 어떤 GPU가 Omniverse를 지원하고, 내 예산으로 사용할 수 있을까? | NVIDIA 공식 AMI의 지원 인스턴스와 vCPU 요구사항을 비교했다. 최종적으로 L40S 48GB GPU를 탑재한 g6e.xlarge를 선정했다. |
| 스토리지 | 512GB가 꼭 필요할까? GPU를 사용하지 않을 때도 비용이 발생할까? | EBS와 Instance Store의 차이, 영구 저장소와 임시 저장소의 특성, 인스턴스 중지 후에도 발생하는 EBS 비용을 이해했다. |
| GPU 용량 부족 | Quota를 승인받았는데 왜 인스턴스를 생성할 수 없을까? | 사용 권한과 실제 물리적 자원의 가용성은 별개라는 것을 알게 됐다. 여러 Availability Zone에서 생성을 시도했다. |
| 자동화 | GPU가 확보될 때까지 계속 수동으로 시도해야 할까? | Launch Template과 AWS CLI를 활용해 인스턴스 생성 재시도 스크립트를 작성했다. |
| 실행 환경 | CloudShell 연결이 끊기면 자동화는 어떻게 유지할까? | Mac에 AWS CLI를 설치하고 로컬 터미널에서 스크립트를 실행했다. caffeinate를 활용해 유휴 절전도 방지했다. |
| 계정 및 인증 | Management Account와 Member Account는 무엇이 다를까? Access Key가 꼭 필요할까? | AWS Organizations, IAM, IAM Identity Center의 역할을 살펴보고 장기 Access Key 대신 SSO 기반 CLI 인증을 구성했다. |
| Windows 인증 | 원격 서버의 로그인 비밀번호는 어디서 얻을까? | EC2 Key Pair의 개인 키를 이용해 Windows 초기 비밀번호를 복호화했다. |
| 원격 접속 | RDP의 3389 포트와 DCV의 8443 포트는 왜 다를까? | 원격 접속 프로토콜의 차이를 이해하고, 불필요한 RDP 포트를 개방하지 않았다. |
| 네트워크 | 왜 브라우저에서 아무런 응답도 받을 수 없을까? | Security Group의 연결 관계, 사설 IP와 공인 IP, IPv4와 IPv6 규칙의 차이를 확인했다. 현재 공인 IPv4에 대한 8443 허용 규칙을 추가했다. |
| TLS 인증서 | 접속은 되는데 왜 비공개 연결이 아니라는 경고가 뜰까? | 서버 인증서의 신뢰 여부와 주소 일치 여부가 네트워크 연결 자체와는 별개의 문제임을 이해했다. |

## 03. 마침내 성공

2026년 12월 15일 오후 5시 34분 29초.

```text
Attempt 16 / 40
SUCCESS! Instance ID: i-052038f5ea331fb06
```

- Cloud: AWS EC2
- Region: us-west-2 (Oregon)
- Instance: g6e.xlarge
- GPU: NVIDIA L40S 48GB
- OS: Windows
- AMI: NVIDIA Omniverse Development Workstation
- Remote Access: Amazon DCV
- Authentication: IAM Identity Center (SSO)

그리고 마침내 MacBook에서 AWS의 Windows 원격 데스크톱에 접속했다.

## 04. 이번 경험을 통해 배운 것

기존에는 회사에서 이미 구축된 인프라 위에서 애플리케이션을 개발하고 운영했다. 서버 설정과 방화벽, 네트워크 연결을 다뤄본 경험은 있었지만, 클라우드 계정부터 컴퓨팅 자원, 인증, 네트워크, 원격 접속까지 직접 연결해 보는 것은 또 다른 경험이었다.

AI가 있어서 이만큼 할 수 있었던 것 같다. 계속 발생하는 새로운 장애물들을 치워나가면서, 왜 이런 설정이 필요한지, 각 구성 요소가 어떤 역할을 하는지, 다른 방법은 없는지 계속 질문했다.

어쩌다보니 Omniverse를 공부하려다가 AWS 인프라부터 공부하게 됐다. 

## 05. 미래의 나에게 남기는 메모

- GPU Quota 승인은 실제 GPU 확보를 보장하지 않는다.
- 인스턴스를 중지하면 다시 시작할 때 GPU 용량 부족 문제가 발생할 수 있다.
- 인스턴스를 중지하더라도 EBS 비용은 발생한다.
- 네트워크 연결, TLS 인증, 사용자 인증은 각각 구분해서 문제를 진단하자.
- 오류 메시지를 정확하게 읽고, 한 번에 하나의 원인을 검증하자.
- 반복적인 작업은 가능한 한 자동화하자.
- AWS 크레딧의 계정 간 공유 및 실제 차감 여부도 확인하자.

한 달 가까이 걸렸지만, 결국 접속했다!

아직 Omniverse로 무엇을 만들어 낸 것은 아니지만, 그래도... 앞으로가 기대 된다.

2026년 12월 15일, 나의 첫 Omniverse 개발 환경 구축 완료.
