# 04. 론ERP MCP 연결 창구

- 저장소: lg56607213/Loanerp, 브랜치 `feature/ai-agent-mcp`, **PR #2** (main 미병합)
- 코드: `src/main/java/com/jdend/erp/agent/` (AgentMcpController, AgentToolService), `BankTransactionService.uploadRows`
- 문서: Loanerp 저장소 `docs/ai-agent-mcp.md`
- 서버에서 빌드 성공 확인 (2026-12-11)

## 방식

- `POST /mcp/{token}` — Streamable HTTP, 상태 없음, JSON-RPC (initialize / ping / tools/list / tools/call)
- 토큰: 서버 `/opt/loanerp/loanerp.env` 의 `AGENT_MCP_TOKEN` (64자리, 대표만 보관). 비우면 404
- `/api/**` 가 아니라 세션 필터를 타지 않음. 법인 선택은 도구마다 `company` 인자
- Claude 커넥터 이름: `Planbloan_MCP`, 주소 `https://erp2.planbloan.co.kr/mcp/<토큰>`

## 도구

| 도구 | 하는 일 |
|---|---|
| list_companies | 활성 법인 목록 (login_users, role=COMPANY) |
| list_accounts | 계정과목표 |
| upload_bank_transactions | 은행내역 저장 (엑셀 업로드와 같은 row_hash 중복 기준) |
| list_unprocessed_bank_transactions | 수납·전표로 처리 안 된 은행내역 |
| search_contracts | 고객명·계약번호로 채권 찾기 |
| preview_repayment | 수납 충당 미리보기 |
| register_repayment | 수납 + 원금·이자 전표 자동 생성 |
| create_voucher | 일반 전표 (대기) |
| list_vouchers | 전표 조회 (onlyAi, status) |
| delete_vouchers | 대기 전표 삭제 |
| delete_repayment | 수납 취소 |
| daily_fund_report | 일일 자금일보 |

## 예정

- 토큰 방식 → OAuth
- 거래처별 계정 규칙 테이블 (대표가 고친 분개를 규칙으로 저장 → 다음부터 자동)
- PR #2 검토 후 main 병합
