# personagent — 박동천 대표 전담 AI 비서 구축 기록

직원 없이 여러 법인을 운영하면서 생기는 자금·회계·세무·일정 관리를
Claude 기반 AI 비서에게 위임하기 위한 작업 기록이다.

> 이 저장소에는 **비밀번호·토큰·API 키를 절대 넣지 않는다.**
> 값이 필요한 곳은 "어디에 있는지"만 적는다.

## 목표

1. 법인 계좌 자금결산·계정분류
2. 사업계획 수립·진행 관리
3. 일정 체크
4. 세무(원천세·부가세)·법령 등 관리 업무
5. 매일 아침 8시 법인별·통합 자금일보 보고

AI가 먼저 처리(분개)하고 → 대표에게 보고 → 대표가 검토·수정 지시 → 기준을 쌓아 점점 정확하게.

## 현재 상태 (2026-12-11)

| 항목 | 상태 |
|---|---|
| Claude ↔ 클로브(Clobe) MCP | ✅ 연결 |
| 론ERP AWS Lightsail 이전 | ✅ 가동 (`erp2.planbloan.co.kr`) |
| 론ERP MCP 연결 창구 (`/mcp/{token}`) | ✅ 서버 배포·Claude 커넥터 연결 (PR #2, main 미병합) |
| ERP 법인 등록 | ⏳ 대표가 등록 예정 (플랜비대부는 보류) |
| 클로브 법인별 재연동 | ⏳ 대표가 진행 예정 |
| 매일 8시 자금일보 예약 작업 | ⏳ 시험 분개 확인 후 설정 |

## 문서

| 문서 | 내용 |
|---|---|
| [docs/01-architecture.md](docs/01-architecture.md) | 전체 구조, 데이터 흐름, 위임 권한 |
| [docs/02-server-setup.md](docs/02-server-setup.md) | Lightsail 서버 구축 기록과 운영 명령 |
| [docs/03-clobe.md](docs/03-clobe.md) | 클로브 연동 현황, 분류 기록, 남은 질문 |
| [docs/04-loanerp-mcp.md](docs/04-loanerp-mcp.md) | 론ERP MCP 도구와 배포 방법 |
| [docs/05-tax.md](docs/05-tax.md) | 세무 업무 분담 방침 |
| [docs/06-todo.md](docs/06-todo.md) | 다음 할 일 |
