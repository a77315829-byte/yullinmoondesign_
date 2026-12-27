# OPENMOON / 팀 Agent 확장 버전

**초기 견적 프로그램을 단독 개발한 뒤, 3인 팀에서 이전 주문 조건을 기억하는 상담 기능을 보완했습니다.**

예를 들어 담당자가 “수량만 200개로 바꿔 줘”라고 요청하면 기존 품목과 규격을 유지할 수 있도록 이전 대화와 견적 정보를 연동했습니다.

[웹 데모](https://openmoon-quote.wjddn5829.chatgpt.site/) · [핵심 코드](backend/app/services/conversation_summary_service.py#L101) · [단독 개발한 초기 버전](https://github.com/a77315829-byte/yullin-moon-design) · [전체 포트폴리오](https://github.com/a77315829-byte/ai-engineer-portfolio)

> 가상 주문으로 견적 검토 과정을 체험할 수 있습니다. 팀 버전의 실제 상담 모델은 실행하지 않습니다.

## 견적 수정 검증

**두 품목 중 현수막 수량만 2장에서 5장으로 바꾸자 규격과 단가는 유지됐고, 금액은 50,000원에서 125,000원으로 바뀌었습니다.**

| 가상 주문에서 바꾼 값 | 다시 조회한 결과 |
|---|---|
| 현수막 수량 2장 → 5장 | 현수막 125,000원과 배너 15,000원으로 합계 140,000원 |
| 현수막 폭 3,000mm → 3,200mm | 대체 단가가 없을 때 기존 단가와 금액을 지우고 전체 합계도 미확정으로 표시 |

인턴 종료 후 [팀 공개 버전 22b8850](https://github.com/a77315829-byte/yullinmoondesign_/tree/22b885038f5959a155cba16df1ef9953a820ba12)에서 가상 주문과 빈 가격·이력 DB로 두 사례를 확인했습니다. 상담 모델이 호출하는 `update_quote_item`과 `get_current_quote`를 직접 실행했습니다. 실제 사용자의 발화를 모델이 해석하는 단계와 팀 버전의 엑셀 저장·발송은 이 두 테스트에 포함하지 않았습니다.

별도로 실행한 기존 테스트 25개에서는 14개가 통과하고 9개가 실패했으며 2개가 건너뛰어졌습니다. 양식 파일 부재와 기존 테스트 입력·함수 인자 불일치 등을 확인했습니다. 두 사례의 결과를 팀 버전 전체의 검증 결과로 확대하지 않습니다.

![코드 기준 처리 흐름](docs/portfolio/architecture.png)

[구성도 SVG 원본](docs/portfolio/architecture.svg)

## 프로젝트와 담당 범위

초기 MVP 이후의 팀 시스템을 정리한 저장소입니다. 저는 전체 업무 상담 Agent와 대화 맥락·견적 변경 흐름을 보완했습니다. 회사 지식·장기기억·과거 견적·단가표의 근거 순서를 두고 Tool 결과를 확인해 응답합니다. 견적 Agent는 발송을 수행하지 않으며 담당자 승인 영역으로 남깁니다. OpenAI 전체 상담 경로에는 웹 검색을 제공합니다.

## 구현 근거

[Agent 반복 실행](backend/app/services/agent_service.py) · [업무 Tool](backend/app/services/agent_tools.py) · [대화 요약](backend/app/services/conversation_summary_service.py)

기존 설치·구현 문서는 [README_DETAILS.md](README_DETAILS.md)에 보존했습니다.
