# OPENMOON / 팀 Agent 확장 버전

**초기 견적 프로그램을 단독 개발한 뒤, 3인 팀에서 이전 주문 조건을 기억하는 상담 기능을 보완했습니다.**

예를 들어 담당자가 “수량만 200개로 바꿔 줘”라고 요청하면 기존 품목과 규격을 유지할 수 있도록 이전 대화와 견적 정보를 연동했습니다.

[웹 데모](https://openmoon-quote.wjddn5829.chatgpt.site/) · [핵심 코드](backend/app/services/conversation_summary_service.py#L101) · [단독 개발한 초기 버전](https://github.com/a77315829-byte/yullin-moon-design) · [전체 포트폴리오](https://github.com/a77315829-byte/ai-engineer-portfolio)

> 가상 주문으로 견적 검토 과정을 체험할 수 있습니다. 팀 버전의 실제 상담 모델은 실행하지 않습니다.

![코드 기준 처리 흐름](docs/portfolio/architecture.png)

[구성도 SVG 원본](docs/portfolio/architecture.svg)

## 프로젝트와 담당 범위

초기 MVP 이후의 팀 시스템을 정리한 저장소입니다. 저는 전체 업무 상담 Agent와 대화 맥락·견적 변경 흐름을 보완했습니다. 회사 지식·장기기억·과거 견적·단가표의 근거 순서를 두고 Tool 결과를 확인해 응답합니다. 견적 Agent는 발송을 수행하지 않으며 담당자 승인 영역으로 남깁니다. OpenAI 전체 상담 경로에는 웹 검색을 제공합니다.

## 구현 근거

[Agent 반복 실행](backend/app/services/agent_service.py) · [업무 Tool](backend/app/services/agent_tools.py) · [대화 요약](backend/app/services/conversation_summary_service.py)

기존 설치·구현 문서는 [README_DETAILS.md](README_DETAILS.md)에 보존했습니다.
