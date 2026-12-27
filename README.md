# 열린문디자인 · AI 견적 자동화 | 3인 팀 버전

**[초기 견적 도구](https://github.com/a77315829-byte/yullin-moon-design)를 단독 개발한 뒤, 3인 팀에서 업무 상담 기능을 추가하고 대화로 품목을 바꾸면 기존 엑셀 견적서도 갱신되도록 수정했습니다.**

이전에는 수량을 수정하면 엑셀이 갱신됐지만, 품목을 추가·교체·삭제하면 기존 파일에 예전 내역이 남았습니다. 네 가지 작업 모두 같은 검증 절차를 거쳐 파일을 갱신하도록 통일했습니다.

[웹 데모](https://openmoon-quote.wjddn5829.chatgpt.site/) · [담당 기능 커밋](https://github.com/kimhonggyeong/OPENMOON_FRONT/commit/034fbb134158f528eb7ea7a0ffadf8bbc0263d90) · [팀 원본 저장소](https://github.com/kimhonggyeong/OPENMOON_FRONT) · [전체 포트폴리오](https://github.com/a77315829-byte/ai-engineer-portfolio)

㈜열린문디자인 기업협력 인턴 · 2026.08.03 – 09.07  
`Python` `FastAPI` `SQLite` `React` `TypeScript` `OpenAI` `Anthropic`

## 팀에서 맡은 일

- **상담 화면과 API** — 특정 주문을 다루는 ‘이 메일’과 메일 선택 없이 제작 전반을 묻는 ‘전체’를 전환할 수 있게 했습니다. [전체 상담 처리](backend/app/services/general_chat_service.py#L36) · [최근 200개 메시지 보관](https://github.com/kimhonggyeong/OPENMOON_FRONT/commit/7fb0048ddb7d7d8b50324a048dc8aa6a0e451e93)
- **견적 수정** — 이전 대화와 견적을 참조해 바뀐 조건만 반영하도록 보완했습니다. 필수값이 비거나 검토가 끝나지 않은 경우에는 기존 파일을 덮어쓰지 않습니다. [대화 요약](backend/app/services/conversation_summary_service.py#L101) · [엑셀 갱신 조건](backend/app/services/agent_tools.py#L798-L832)
- **고객용 문서** — 견적서에 표시할 사양을 선택할 때 원본 데이터가 지워지던 문제와 고객용 PDF에서 품목명이 축약되던 문제를 해결했습니다. [사양 선택 수정](https://github.com/kimhonggyeong/OPENMOON_FRONT/commit/20d25c2226bf5c4f68792ccb58da0da50e10128f) · [PDF 수정](https://github.com/kimhonggyeong/OPENMOON_FRONT/commit/f925a296681116a1bb54605630384425a9317101)
- **사내 접속 환경** — 사내 PC를 서버로 쓰고 NAS를 연결해 별도 서버 구매 없이 여러 직원이 함께 접속하도록 구성했습니다. 설치와 사용 방법도 안내했습니다.

## [가상 주문으로 직접 확인하기](https://openmoon-quote.wjddn5829.chatgpt.site/)

1. **예제 불러오기**를 누르고 메일 원문, 첨부 CSV와 분석 결과를 비교합니다. PC에서는 창을 옮기거나 접고 경계를 끌어 크기를 바꿀 수 있습니다.
2. **Agent**에서 ‘배너 5매로 변경’을 누른 뒤 ‘7매로 변경’만 입력합니다. 현수막은 1매로 유지되고 배너만 7매로 바뀝니다.
3. **견적서 생성**에서 가상 NAS의 기존 엑셀에 시트를 추가하거나 새 파일을 선택합니다. 부가세 포함 **295,900원**을 확인하고 엑셀과 고객용 PDF를 저장할 수 있습니다.

> **공개 데모**에서는 팀 버전의 화면에 가상 주문과 규칙 기반 상담을 연결했습니다. 사내 NAS와 외부 AI에 접속하거나 메일을 발송하지 않습니다. 새로고침하면 주문과 견적 내역이 초기화됩니다.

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

## 코드와 실행

[상담 처리](backend/app/services/agent_service.py) · [품목 조회와 수정](backend/app/services/agent_tools.py) · [설치 및 실행 문서](README_DETAILS.md)
