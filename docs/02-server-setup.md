# 02. 론ERP 서버 (AWS Lightsail)

2026-12-11 구축. 기존에는 회사 PC + Cloudflare 터널로 운영했다.
(EC2 `jdend ERP-server`는 렌터카 ERP 전용이라 별도로 둔다.)

## 서버 정보

| 항목 | 값 |
|---|---|
| 서비스 | AWS Lightsail, 서울 ap-northeast-2a |
| 인스턴스 | `person_erp` — Ubuntu 24.04 LTS, 4GB RAM, 2 vCPU, 80GB SSD, 이중 스택 |
| 고정 IP | Lightsail 고정 IP 연결됨 (콘솔에서 확인) |
| 방화벽 | SSH(22)만 허용. 80·443·3306 닫힘 |
| 시간대 | Asia/Seoul, 스왑 2GB |
| Java / MySQL | OpenJDK 17.0.21 / MySQL 8.0.46 (127.0.0.1 에만 바인딩) |
| 접속 주소 | https://erp2.planbloan.co.kr (Cloudflare 터널 `loanerp-aws2`) |

## 디렉터리

```
/opt/loanerp/
├── app/                 # git 저장소 (lg56607213/Loanerp), 현재 feature/ai-agent-mcp 브랜치
├── current/loan-erp.jar # 실행 중인 jar
└── loanerp.env          # 환경변수 (chmod 600) — DB 비밀번호, AGENT_MCP_TOKEN 등. 커밋 금지
```

- systemd 서비스: `/etc/systemd/system/loanerp.service` (User=ubuntu, -Xmx1g, 포트 8080, 자동 재시작)
- DB 계정: `loanerp@localhost` — `loan\_%` DB 에만 전체 권한
- DB: `loan_auth`(운영), `loan_erp`(템플릿, 테이블 47개·계정과목 78개 시딩 완료), 법인별 `loan_company_*`
- GitHub 접근: 서버 배포 키 `~/.ssh/loanerp_deploy` (Loanerp 저장소 읽기 전용 Deploy key)
- cloudflared: Cloudflare 원격 관리 터널을 서비스로 설치. 경로 `erp2.planbloan.co.kr → http://localhost:8080`

## 구축 순서 (실제로 한 것)

1. Lightsail 인스턴스 생성 → 고정 IP 연결 → 방화벽 80 삭제
2. 시간대·스왑 설정, `apt upgrade`, `openjdk-17-jdk-headless mysql-server git unzip` 설치
3. MySQL `loanerp` 계정 생성 (비밀번호는 대표 보관)
4. 배포 키 생성 → GitHub Loanerp에 읽기 전용 등록 → `git clone` → `./mvnw -DskipTests package`
5. `local/1-create-databases.sql` 로 DB 2개 생성
6. 템플릿 시딩: `DB_URL_AUTH` 를 `loan_erp` 로 바꿔 앱을 한 번 기동 (`DefaultAccountSeeder` 로그 확인)
7. systemd 서비스 등록 → `curl localhost:8080/login.html` 200 확인
8. 운영자 계정 `admin` 생성 (login_users, PLATFORM_ADMIN)
9. cloudflared 설치 → 터널 생성 → 경로 추가 (`erp2`)
10. MCP 브랜치 빌드·배포, `AGENT_MCP_TOKEN` 생성, Claude 커넥터 `Planbloan_MCP` 연결

## 겪은 함정

- 브라우저 SSH에 여러 줄 붙여넣기 시 `^[[200~` 가 붙음 → `bind 'set enable-bracketed-paste off'`
- 브라우저 SSH에서 한글이 깨짐 → 명령은 영어로만
- `read -p "..."` 의 따옴표 안에 비밀번호를 넣는 실수 / `!` 는 bash 히스토리 확장 오류
- 저장소가 비공개라 HTTPS clone 시 로그인 요구 → 배포 키 사용. 배포 키는 저장소 하나에만 등록 가능
- env 파일의 DB URL 에 `&` 가 있어 따옴표 필수 (`set -a; . ./loanerp.env`)
- cloudflared 설치 명령을 여러 줄 한 번에 붙이면 마지막 줄 미실행
- **터널 토큰이 화면 캡처로 노출됨 → 해당 터널 삭제 후 재생성** (토큰 노출 시 항상 재발급)
- Claude 내장 브라우저에서는 Lightsail 터미널 클립보드 붙여넣기 불가 → 일반 Chrome 사용

## 운영 명령

```bash
# 상태 / 로그
sudo systemctl status loanerp
sudo journalctl -u loanerp -n 100 --no-pager
sudo systemctl is-active cloudflared

# 업데이트 배포
cd /opt/loanerp/app && git pull && ./mvnw -q -DskipTests package \
  && cp target/loan-erp-0.0.1-SNAPSHOT.jar /opt/loanerp/current/loan-erp.jar \
  && sudo systemctl restart loanerp

# 헬스체크
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/login.html
```

## 남은 서버 작업

- [ ] OS 보안 업데이트 적용 후 재부팅 (Lightsail 콘솔 권고, "System restart required")
- [ ] 매일 밤 DB 덤프 백업(서버 7일치 + S3) 스크립트
- [ ] Lightsail 자동 스냅샷 켜짐 확인
- [ ] `erp.planbloan.co.kr` 를 새 서버로 전환 (기존 회사 PC 터널 `planbloan-erp-svr` 은 현재 중단 상태)
- [ ] Cloudflare Access 적용 시 `/mcp/*` 경로는 예외 처리
