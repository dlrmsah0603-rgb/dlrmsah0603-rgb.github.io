---
title: "[AntiCord] 개발 종료 회고"
date: 2026-12-25 23:08:00 +0900
categories: [Projects, AntiCord]
tags: [development, discord-bot, Antigravity]
---

# AntiCord 개발 종료 회고

- **저장소:** [github.com/dlrmsah0603-rgb/AntiCord](https://github.com/dlrmsah0603-rgb/AntiCord)
- **최종 상태:** 자동화 테스트 `27/27` · 실환경 수동 검증 `11/11` 완료 (`master` `a6f5b43`)
- **개발 종료일:** 2026-12-25 (공식 앱 출시: 2026-12-21)

---

## 다 끝내고 나서 본 소식

2026년 12월 21일 새벽.  
**AntiCord**(Google Antigravity용 Discord MCP 브리지)의 실환경 검증 11개 항목을 전부 통과시키고, Gateway 단절 버그까지 고치고, `README.md`도 GitHub에 보기 좋게 다듬고, 여러 프로젝트를 구분하려고 `project_name`까지 붙여서 `master`에 최종 병합했다.

노션 문서도 *"프로젝트 마무리"*로 닫고, 블로그 개발기 초안까지 뽑아뒀다.

> 이용 로그

<img width="353" height="738" alt="image" src="https://github.com/user-attachments/assets/64c1ca28-19ea-4918-ba71-c57147ee8ea7" />

그리고 같은 날, **Google이 공식 Antigravity 모바일 앱(Android/iOS)을 출시했다.**

---

## 내가 MCP로 돌아돌아 풀려던 문제들

AntiCord를 만든 이유는 단순했다. Antigravity 에이전트가 작업할 때 IDE 앞을 떠나 있어도 Discord(모바일/PC)로 진행률을 보고, 질문에 답하고, `git push`·삭제·병합 같은 작업 전에 한 번 더 승인/거부를 누르고 싶었다.

그래서 로컬 Python MCP 서버(`discord_mcp_bridge.py`)를 만들어 다음 4개 도구를 붙였다.

- `request_approval`: 허용/거부 버튼, 미응답·단절 시 자동 거부(Fail-Closed)
- `ask_user`: 최대 4개 객관식 버튼 + 직접 입력 Modal
- `notify_progress`: 동일 `task_id` Embed 제자리 수정 진행률 바
- `list_pending_requests`: 대기 요청과 봇 연결 상태 조회

그런데 실전에서 써보면서 바로 한계에 부딪혔다.  
Antigravity가 `BypassSandbox: true` 명령을 실행할 때 띄우는 **내장 권한 승인 팝업(`Allow ...?`)**과 MCP 도구 최초 허용 팝업은 IDE 자체 보안 계층이라, MCP 브리지가 가로채거나 Discord로 대신 눌러줄 수 없었다.

즉, 내가 만든 건 결국 ***"IDE 보안 팝업 원격 클릭기"***가 아니라 ***"모바일 보조 알림창"***이었다. 그 한계를 솔직하게 정리해서 `README.md`에 적어두고 프로젝트를 닫았다.

그리고 공식 앱은 정확히 그 지점까지 네이티브로 들고 나왔다.

- 암호화된 WebRTC + QR 페어링으로 로컬 PC 원격 제어
- 모바일에서 **터미널 명령 승인/거부** 및 **코드 Diff 검토**
- 프로젝트 통합 대시보드와 완료/입력 대기 스마트 푸시 알림

---

## 그럼 AntiCord는 그냥 헛수고였을까?

솔직히 만든 걸 당장 안 쓰게 된 건 조금 허무하다.  
그래도 돌이켜보면 남는 게 분명히 있었다.

1. **오프라인 Mock 테스트가 못 잡은 진짜 버그를 잡았다.**  
   실제로 PC 네트워크를 잠깐 껐다 켜서 Gateway 단절 테스트를 해보니, 서버는 즉시 Fail-Closed로 `approved: false`를 반환했는데 Discord 화면에는 `허용`·`거부` 버튼이 그대로 살아 있었다. 오프라인 상태라 `msg.edit`이 실패해 버려졌던 것. `pending_ui_updates` 재시도 큐를 추가해 재연결 직후 자동으로 버튼이 비활성화되도록 고쳤다.
2. **실환경 테스트의 중요성을 체감했다.**  
   `DISCORD_CHANNEL_ID`에 서버 ID를 잘못 넣어 `404 Unknown Channel`을 만난 것부터, 300초(5분)를 실제로 기다려 타임아웃을 확인한 것, `@everyone` 멘션이 Zero-Width Space로 차단되는지 모바일에서 직접 확인한 것까지 전부 손으로 해보고 나서야 확신이 생겼다.
3. **보안 경계를 코드로 다뤄봤다.**  
   민감 파일명 차단, 정규식 시크릿 마스킹, 허용 사용자 ID 재검증, Fail-Closed와 `CancelledError` 전파, 전역 락 직렬화 같은 것들을 한 번 직접 짜고 테스트해 본 경험은 공식 앱이 대신해 주지 않는다.

---

## 마무리

오늘부로 **AntiCord의 개발과 유지보수를 종료**한다.

앞으로 실제 원격 제어와 승인은 공식 Antigravity 모바일 앱을 쓸 생각이다. AntiCord 저장소는 누군가 비슷한 로컬 MCP 브리지를 만들거나 참고할 때 볼 수 있는 **구현 및 실전 검증 기록**으로 그대로 남겨 둔다.

다음부터는 공식 출시 소식을 잘 찾아보도록 하자.
