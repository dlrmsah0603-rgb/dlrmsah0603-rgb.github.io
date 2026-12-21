---
title: "AntiCord 개발기 (Discord용 Antigravity 알림/응답 봇)"
date: 2026-12-21 18:00:00 +0900
categories: [Projects, AntiCord]
tags: [Antigravity, Discord bot]
---

# Google Antigravity × Discord MCP 브리지(AntiCord) 개발 및 실전 검증기

> **한 줄 요약:** Google Antigravity 에이전트의 진행률·질문·사전 승인 요청을 내 Discord로 받아보는 로컬 Python MCP 브리지 **AntiCord**를 만들고, 실제 환경에서 검증하며 마주친 버그와 현실적인 한계까지 정리한 기록입니다.
>
> - **저장소:** [github.com/dlrmsah0603-rgb/AntiCord](https://github.com/dlrmsah0603-rgb/AntiCord)
> - **환경:** Windows · Python 3.12 · `mcp 2.3.0` (`1.x`/`2.x` 호환) · `discord.py 2.7.1`
> - **최종 기준 커밋:** `master` `a6f5b43` (`develop` `ba21309`)

---

## 1. 왜 만들었나 & 어떤 구조인가

Antigravity로 다단계 작업을 돌리다 보면 진행 상황을 확인하거나, 중간 갈림길에서 선택을 하거나, `git push`·삭제·병합 같은 작업 전에 한 번 더 확인해야 하는 순간이 생깁니다. 이때 매번 IDE 창을 보고 있지 않아도 **Discord(모바일/PC)로 알림을 받고 버튼으로 응답**할 수 있게 만든 로컬 Python MCP 서버가 **AntiCord**(`discord_mcp_bridge.py`)입니다.

처음부터 명확히 그어둔 보안 경계는 두 가지였습니다.

1. **외부 봇이 Antigravity 세션을 직접 시작하거나 작업 큐를 오케스트레이션하지 않는다.** 사용자가 직접 시작한 Antigravity 세션이 필요할 때 MCP 클라이언트를 통해 브리지를 호출하는 구조입니다.
2. **Discord 승인은 Antigravity IDE의 기본 터미널 승인·샌드박스·안전장치를 대체하거나 우회하지 않는다.**

### 동작 흐름 (로컬 자식 프로세스)

별도 서버에 배포할 필요 없이 **내 PC에서 Antigravity가 켜져 있을 때만** 함께 돌아갑니다.

```mermaid
sequenceDiagram
    autonumber
    participant IDE as Antigravity IDE (내 PC)
    participant Bridge as discord_mcp_bridge.py (로컬 MCP 서버)
    participant Discord as Discord API / Gateway
    participant User as 나 (모바일 / PC Discord)

    IDE->>Bridge: Antigravity 실행 시 stdio 자식 프로세스 자동 시작
    Note over Bridge: 초기 상태: 대기 중 (Lazy Connect)

    IDE->>Bridge: MCP 도구 호출 (request_approval / ask_user / notify_progress)
    Bridge->>Discord: 첫 호출 시 봇 로그인 및 Embed + 버튼 전송
    Discord-->>User: 비공개 채널 알림 수신

    User->>Discord: 허용 / 거부 / 선택지 버튼 또는 Modal 답변 입력
    Discord-->>Bridge: Interaction 이벤트 전달 (ALLOWED_USER_ID 검증)
    Bridge->>Discord: 메시지 상태 업데이트 및 버튼 비활성화 (Web 열기 유지)
    Bridge-->>IDE: JSON 결과 반환

    Note over IDE,Bridge: Antigravity 종료 시 로컬 브리지 프로세스도 자동 종료
```

### 제공 MCP 도구 (4개)

| 도구 | 역할 |
| --- | --- |
| `request_approval` | 작업 요약·대상 범위·위험도·프로젝트명을 Embed로 보내고 허용/거부 응답 대기 (타임아웃·단절·오류 시 Fail-Closed) |
| `ask_user` | 최대 4개 객관식 버튼 + 직접 입력 Modal로 답변 수집 |
| `notify_progress` | 동일 `task_id`의 기존 Embed를 제자리 수정해 진행률 바 갱신 (`in_progress`, `waiting`, `completed`, `failed`) |
| `list_pending_requests` | 대기 중인 승인/질문의 ID prefix, 유형, 프로젝트명, 요약, 경과 시간, 봇 연결 상태 조회 |

---

## 2. 설계 및 구현 (2026-12-16 ~ 2026-12-19)

초기 설계와 정적 코드 검토(2026-12-16)를 거친 뒤, 2026-12-19에 로컬 저장소 구현과 오프라인 테스트를 올렸습니다(`5a9a2b1`). 구현 시 가장 신경 쓴 부분은 **보안·동시성·취소 처리**였습니다.

- **시크릿 분리 및 마스킹**
  - `DISCORD_BOT_TOKEN`, `DISCORD_CHANNEL_ID`, `ALLOWED_USER_ID`, 선택 `APPROVAL_TIMEOUT_SEC`(기본 120초, 적용 범위 10~540초)을 설정 파일이 아닌 Windows 사용자 환경변수로 분리했습니다.
  - `.env`, `cookies.txt`, `credentials.json`, `id_rsa`, `.pem`, `.key`, `token.json` 같은 민감 파일명이 포함된 텍스트는 전달 자체를 차단합니다.
  - `Authorization: Bearer/Basic`, `KEY`/`TOKEN`/`SECRET`/`PASSWORD` 등 key-value(JSON 따옴표 보존), `sk-`/`ghp_`/`AIza`/`xoxb-` 프리픽스를 정규식으로 마스킹하고, 모든 Discord 상호작용에서 `ALLOWED_USER_ID`를 매번 재검증합니다.
- **동시성과 취소 전파**
  - `bot_start_lock`, 단일 `bot_task`, `bot_connected_event`로 봇 생명주기를 관리하고, Gateway 단절 시 대기 중인 Future를 즉시 Fail-Closed 처리합니다.
  - `safe_edit_message`는 별도 백그라운드 Task와 `asyncio.shield`로 UI 업데이트를 보호하되 호출자의 `CancelledError`는 그대로 전파합니다.
  - 진행률 메시지는 전역 `progress_cache_lock`으로 직렬화하고 캐시 한도를 50개(`MAX_PROGRESS_CACHE = 50`)로 제한했습니다. 기존 메시지 수정에서 `discord.NotFound`가 난 경우에만 새 메시지를 만들고, `completed`/`failed` 후 캐시에서 제거합니다.
- **의존성 호환 및 Web 바로가기**
  - `mcp 2.x`(`MCPServer`)와 `mcp 1.x`(`FastMCP`)를 모두 지원하도록 맞췄습니다.
  - 모든 Embed에 `Web 열기`(`https://antigravity.google.com`) 링크 버튼을 붙이고, `disable_all_items()`에서 링크 버튼만 제외해 응답·타임아웃·취소 후에도 바로가기가 살아 있도록 했습니다.

초기 구현 직후 오프라인 Mock + MCP Stdio 핸드셰이크 기반 `unittest` 25개를 모두 통과시켰습니다.

---

## 3. 실환경 연동과 수동 검증에서 겪은 일들 (2026-12-20 ~ 2026-12-21)

오프라인 테스트만 통과한 상태에서는 실제 Discord·Antigravity 연동이 검증되지 않았기 때문에, 준비부터 11개 수동 검증 체크리스트까지 하나씩 실전으로 밟아 나갔습니다.

### 1) 문서 내 개인 경로 정리 (`54d85aa`)
검증을 시작하기 전에 `README.md`와 `mcp_config.example.json`에 남아 있던 개인 로컬 경로를 `C:\path\to\AntiCord\...` 플레이스홀더로 교체했습니다.

### 2) 전용 봇 분리와 `404 Unknown Channel` 트러블슈팅
기존에 쓰던 다른 봇 토큰을 공유하면 같은 토큰으로 프로세스가 2개 떠서 Interaction ACK 충돌이 날 수 있어, 비공개 서버 전용 봇을 새로 만들고 최소 권한(`View Channels`, `Send Messages`, `Embed Links`, Privileged Gateway Intents 모두 OFF)만 부여했습니다.

환경변수와 `mcp_config.json`을 등록하고 첫 연결 테스트를 돌렸을 때 봇 로그인(`bot_connected: true`)과 `APPROVAL_TIMEOUT_SEC=300` 적용은 성공했지만, `notify_progress`에서 아래 오류가 발생했습니다.

```text
404 Not Found (error code: 10003): Unknown Channel
```

봇이 볼 수 있는 서버와 채널 목록을 확인해 보니, `DISCORD_CHANNEL_ID`에 **텍스트 채널 ID가 아니라 서버 ID**를 복사해 넣어둔 상태였습니다. 올바른 텍스트 채널 ID로 바꾼 뒤 재시작하자 바로 Embed 전송과 제자리 수정(`(수정됨)` 상태에서도 `Web 열기` 버튼 유지)이 정상 동작했습니다.

### 3) 실전 테스트로 잡아낸 진짜 버그 — Gateway 단절 후 버튼이 살아있는 문제 (`2bb8659`)
승인 허용/거부, 객관식 버튼, 직접 입력 Modal, `@everyone` 멘션 차단(Zero-Width Space 삽입), 병렬 다중 승인, Antigravity Stop 버튼 취소까지 순조롭게 통과한 뒤, **승인 대기 중 PC 네트워크를 잠깐 껐다 켜는 Gateway 단절 테스트**를 진행했습니다.

- 서버 쪽은 기대대로 29초 만에 `approved: false` (`Discord Gateway disconnected (Fail-Closed)`)를 반환했고, 재연결 후 `bot_connected: true`, `pending_count: 0`으로 복구되었습니다.
- **그런데 Discord 화면을 보니 `허용 (Approve)` / `거부 (Reject)` 버튼이 그대로 켜져 있었고**, 눌러보자 `AntiCord 님이 적시에 응답하지 않았어요` 오류가 떴습니다.

원인은 명확했습니다.
1. 네트워크가 끊기는 순간 `on_disconnect()`가 대기 Future를 즉시 실패시켰습니다.
2. `except Exception`이 `safe_edit_message()`로 메시지 상태 변경과 버튼 비활성화를 시도했지만, **그 시점에 오프라인 상태라 수정 요청이 실패**하고 경고 로그만 남긴 채 버려졌습니다.
3. 직후 `finally`의 `_cleanup_request()`가 `view.stop()`으로 버튼 리스너를 꺼버렸습니다.

오프라인 Mock 테스트에서는 `msg.edit`이 항상 성공하도록 되어 있어서 발견하지 못했던, **실전 테스트 덕분에 잡은 UX 버그**였습니다.

**해결 방법:**
- `pending_ui_updates` 큐(최대 50개, 메시지 ID 기준 중복 제거)를 추가해 `NotFound`/`Forbidden` 같은 영구 오류를 제외한 일시적 수정 실패를 보관합니다.
- `on_ready()`와 `on_resumed()`에서 `_flush_pending_ui_updates()`를 백그라운드 Task로 실행해, 재연결 직후 자동으로 메시지를 `⚠️ 통신 오류로 자동 거부됨 (Fail-Closed)`로 바꾸고 버튼을 비활성화하도록 고쳤습니다.
- 재연결 재시도 단위 테스트(`test_safe_edit_message_retries_on_reconnect`)를 추가하고, Antigravity 재시작 후 다시 네트워크를 끊었다 연결해 실제로 버튼이 자동 비활성화되는 것까지 확인했습니다.

마지막으로 300초(5분) 실제 타임아웃 테스트까지 통과해 **실환경 수동 검증 11/11 항목을 모두 완료**했습니다.

---

## 4. 써보면서 마주친 현실적인 한계와 후속 개선

구현과 테스트를 마친 뒤 실제로 써보면서, 처음 기대와 달랐던 점과 추가로 필요해진 기능도 정리했습니다.

### 1) IDE 내장 `Allow ...?` 팝업은 Discord로 오지 않는다 (`3e747f0`)
다른 대화에서 작업할 때 Antigravity의 `Allow ...?` 권한 팝업이 떴는데 Discord로 아무 알림도 오지 않았습니다. 확인해 보니 이유가 두 가지였습니다.

1. **전역 규칙 미등록:** `~/.gemini/config/AGENTS.md`에 `discord-bridge` 호출 규칙이 없어서 에이전트가 도구를 호출하지 않았습니다.
2. **서로 다른 보안 계층:** 규칙을 추가하더라도 `BypassSandbox: true` 터미널 실행 승인 창이나 `Allow using this MCP tool?` 같은 **Antigravity IDE 내장 팝업 자체는 MCP가 가로채거나 Discord로 대체할 수 없습니다.**

솔직히 말하면, 매번 처음 보는 위험 명령을 승인해야 하는 완전 무인 원격 제어 용도라면 IDE 팝업 앞에서 멈추기 때문에 체감 효용이 떨어집니다. 대신 `discord-bridge`의 4개 도구 최초 호출 시 뜨는 `Allow using this MCP tool?` 팝업에서 **`3. Yes, and always allow`**를 한 번 선택해 두고, 자주 쓰는 명령도 허용해 두면 **모바일에서 진행률·완료 알림·중간 질문·사전 확인을 받는 보조 알림 브리지**로는 충분히 편합니다.

이 차이를 숨기지 않고 `README.md`에 **"Discord로 오는 알림 vs 오지 않는 알림"** 섹션으로 명확히 문서화했습니다.

### 2) 전용 채널 분리와 `project_name` 표시 추가 (`ba21309`)
- 일반 채널에서 전용 `#antigravity` 채널로 분리했습니다.
- 여러 프로젝트를 동시에 작업할 때 어느 프로젝트에서 온 알림인지 바로 알 수 있도록 `request_approval`, `ask_user`, `notify_progress`에 선택 인자 `project_name`(최대 60자 위생 처리)을 추가해 Embed 제목에 `[프로젝트명]`이 표시되도록 했고, `list_pending_requests`에도 `project` 필드를 포함했습니다.
- 전역 규칙(`~/.gemini/config/AGENTS.md`)에도 `discord-bridge` 호출 시 현재 활성 워크스페이스 폴더명을 `project_name`으로 함께 전달하도록 추가했습니다.

---

## 5. 최종 결과 요약

- **오프라인 자동화 테스트:** `py_compile` + `unittest` **27 / 27 통과** (Mock + MCP Stdio 핸드셰이크)
- **실환경 수동 검증:** Discord 전용 봇 · Antigravity IDE **11 / 11 통과**
- **GitHub 반영:** `develop` → `master` (`a6f5b43`) 병합 완료
  - `5a9a2b1`: 초기 구현 및 오프라인 테스트
  - `54d85aa`: 예시 설정·README 로컬 경로 플레이스홀더 정리
  - `2bb8659` / `afaf89d`: 재연결 UI 업데이트 재시도 큐 추가 및 수동 검증 반영
  - `6b7e0d0` / `1430b2b`: README Mermaid 동작 흐름 다이어그램 추가 및 개편
  - `3e747f0` / `0aea90e`: Discord 알림 범위(오는 것/안 오는 것) 및 사용 팁 문서화
  - `ba21309` / `a6f5b43`: `project_name` 표시 지원 및 테스트 추가

### 마치며
단순히 "되게만 만드는 것"보다 **실제 네트워크를 끊어보고, 5분 타임아웃을 기다려보고, 실제 다른 대화에서 써보면서** 오프라인 테스트가 못 잡던 UI 버그와 IDE 보안 계층의 현실적인 한계까지 정확히 확인하고 문서화할 수 있었던 프로젝트였습니다.
