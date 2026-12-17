# AWS EC2에 웹 페이지 배포하기

서울 리전에서 AWS 콘솔로 EC2 한 대를 만들고, SSH로 접속해 Caddy를 설치했습니다. 맥에서 **`GET /health`로 HTTP 200과 본문 `OK`를 확인**한 뒤 실습 리소스를 정리했습니다.

## 1. 외부 요청이 EC2에 도달하는 경로

![VPC의 퍼블릭 서브넷에 배치한 EC2와 인터넷 게이트웨이, 라우팅 테이블, 보안 그룹](docs/architecture.png)

- **요청** — 사용자가 퍼블릭 IP로 접속하면 인터넷 게이트웨이(IGW)를 거쳐 퍼블릭 서브넷의 EC2에 요청이 도착합니다. Caddy가 80번 포트에서 요청을 처리합니다.
- **응답** — 서브넷의 라우팅 테이블에 `0.0.0.0/0 → IGW`를 설정해 외부 사용자에게 응답을 보낼 경로를 마련했습니다.

보안 그룹에서는 웹 접속과 서버 관리를 구분해 인바운드 규칙을 두 개만 허용했습니다.

| 용도 | TCP 포트 | 허용한 출발지 |
| --- | --- | --- |
| 웹 페이지와 상태 확인 | 80 | 모든 IPv4 주소(`0.0.0.0/0`) |
| SSH 서버 관리 | 22 | 제 공인 IPv4 주소 한 개(`/32`) |

## 2. 외부 접속 검증

**방식 B**를 선택했습니다. 응답 코드와 본문을 함께 확인할 수 있도록 Caddy에서 `/health` 요청에 항상 `200`과 `OK`를 반환하도록 설정했습니다.

2026년 12월 17일 13:45(한국 시간)에 EC2 외부에서 실행한 결과입니다. `http://13.125.34.244/health`는 실습 당시 주소이며 서버는 종료했습니다.

![맥에서 curl로 확인한 HTTP 200 응답과 본문 OK](docs/health.png)

[브라우저에서 확인한 첫 화면](docs/browser.png)

## 3. 접속 오류와 해결 과정

서버 내부에서는 정상 응답을 받았지만 브라우저에서 HTTPS 접속이 실패했습니다. `caddy validate` 경고를 보고 Caddy가 HTTP 80번 포트만 사용한다는 점을 확인했습니다. 같은 IP에 `http://`를 명시하자 페이지가 열렸습니다.

VPC 상세 화면에서는 IAM 조회 권한이 부족했습니다. 오류에 표시된 API를 확인하고 서울 리전에서 `ec2:Describe*`를 허용해 누락된 두 조회 작업을 다시 확인했습니다.

[트러블슈팅 보고서](docs/troubleshooting.md) · [IAM 정책](infra/iam-policy.json)

## 4. 실습 리소스 정리

`Project=cds-publish-web` 태그와 리소스 ID로 실습 대상을 구분했습니다.

- EC2를 종료하고 EBS 볼륨이 남아 있지 않은지 확인했습니다. 자동 할당 IP를 사용해 별도로 할당한 탄력적 IP는 없었습니다.
- 보안 그룹, 서브넷, 라우팅 테이블을 삭제하고 IGW를 분리·삭제한 뒤 VPC를 삭제했습니다.

[리소스별 정리 체크리스트](docs/cleanup-checklist.md)에서 삭제 결과를 확인할 수 있습니다. Billing에서 실제 청구액 확인은 남아 있습니다.

<details>
<summary>부록 · 같은 구성을 CloudFormation으로 재현하기</summary>

[배포 템플릿](infra/web.yml) · [실습 스크립트](infra/lab.sh)

### 자동 배포

실습 전용 IAM 사용자 또는 역할에 [실습 정책](infra/iam-policy.json)을 적용합니다. AWS CLI v2에 해당 자격 증명을 연결하고, Billing의 프리 티어·크레딧 화면에서 적용 범위를 확인합니다. 배포 스크립트는 서울 리전에서 프리 티어 대상 `t3.micro`와 Canonical Ubuntu 24.04 AMI를 확인한 뒤 진행합니다.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/cds-publish-web -C cds-publish-web
./infra/lab.sh deploy ~/.ssh/cds-publish-web.pub "$(curl -fsS https://checkip.amazonaws.com)"
```

개인키는 `~/.ssh`에 보관합니다. 배포 명령은 공개키를 EC2 키 페어로 등록하고 스택을 생성합니다. 부팅 중 `web.yml`의 `UserData`가 Caddy를 설치하고 사이트와 `/health`를 설정합니다.

### 자동 배포 후 검증 절차

`./infra/lab.sh status`에서 `HealthUrl`과 `PublicIp`를 확인합니다. 아래의 `<퍼블릭_IP>`는 실습 인스턴스에 할당된 주소로 바꿉니다.

```bash
ssh -i ~/.ssh/cds-publish-web ubuntu@<퍼블릭_IP>
sudo cloud-init status --wait
systemctl is-active caddy
curl -i http://localhost/
curl -i http://localhost/health
curl -fsS -o /dev/null -w '%{http_code}\n' https://example.com
```

SSH에서 나와 **EC2 외부의 터미널**로 아래 요청을 보냅니다.

```bash
curl -i http://<퍼블릭_IP>/health
```

### 비용 추정과 자동 배포 리소스 정리

실습 당시 온디맨드 기준 서울 `t3.micro` 약 **$0.013/시간**, 퍼블릭 IPv4 **$0.005/시간**, gp3 8 GiB 약 **$0.001/시간**으로, 고정 리소스 비용은 합계 **시간당 약 $0.019**입니다. 세금과 데이터 전송료는 별도입니다. 증빙을 수집한 직후 삭제합니다. 콘솔에서 직접 만든 서버는 수동으로 종료합니다. 자동 배포 스크립트를 사용한 경우에만 첫 부팅 때 60분 뒤의 종료를 예약합니다. 종료 시 EC2와 루트 볼륨이 함께 삭제되며 스택은 별도로 정리합니다. [EC2 요금](https://aws.amazon.com/ec2/pricing/on-demand/) · [퍼블릭 IPv4 요금](https://aws.amazon.com/vpc/pricing/) · [EBS 요금](https://aws.amazon.com/ebs/pricing/)

```bash
./infra/lab.sh cleanup
```

`Project=cds-publish-web` 태그와 `cds-publish-web` 스택 이름을 사용합니다. 삭제 명령은 스택이 삭제될 때까지 대기하고, 별도로 등록한 실습용 키 페어를 삭제한 뒤 같은 태그의 잔여 리소스를 조회합니다. [정리 체크리스트](docs/cleanup-checklist.md)에 실제 결과를 기록합니다.

</details>
