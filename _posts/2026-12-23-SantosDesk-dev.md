---
title: "[SantosDesk] 2026-12-23 개발일지 (Phase 2~3 완료, GTA V Enhanced 3D TV 가상 모니터 출력 및 인게임 이슈 전체 해결)"
date: 2026-12-23 18:21:00 +0900
categories: [Projects, SantosDesk]
tags: [SantosDesk, Cpp, DirectX12, GTA5Enhanced, ScriptHookV, MinHook, MttVDD, VirtualDisplay, 개발일지]
---

# [SantosDesk] 2026-12-23 개발일지 (Phase 2~3 완료, GTA V Enhanced 3D TV 가상 모니터 출력 및 인게임 이슈 전체 해결)

## 1. 오늘의 목표

Phase 1(`124bc16`)에서 데몬/TestHost 안정화와 Named Pipe IPC 데드락 해결을 마친 뒤, 실제 《GTA V 인핸스드(Enhanced)》(`1.0.1158.16`, `-nobattleye`) 실내 TV 화면(FBO)에 독립 Windows 바탕화면을 출력하기까지 다음 과제들이 남아 있었습니다.

1. **MttVDD 가상 모니터 실환경 검증 및 독립 바탕화면 UX 보강**: 물리 모니터 폴백 차단(`requireVirtualDisplay`), 작업표시줄 표시 정책(`coverTaskbar`), 배경화면 선택, 다중 선택/삭제, 자동화 테스트 편입
2. **GTA V Enhanced 어댑터(Layer 3) 구현**: 컴파일 타임 SDK 의존 없는 동적 `ScriptHookV.dll` 브리지, DX12 오프스크린 RT 트래커, `F9` ImGui 인스펙터
3. **인게임 3D TV 출력 및 연출 안정화**: 실제 게임 내에서 가상 모니터 영상이 TV FBO에 정상 출력되는지 확인하고, 카메라 시야 고정 및 캐릭터 가림 문제 해결
4. **인게임 통합 테스트 후속 이슈 해결**: 마우스 좌측 갇힘, TV 글씨 가독성, 창 오배치, `ERR_GFX_STATE` 크래시, 미니맵/ESC UX, 화면 바깥 하얀 점 원인 규명

오늘은 Phase 2~3 구현부터 인게임 통합 테스트에서 확인된 TV 출력·카메라 고정·캐릭터 숨김(`6a39279`), 후속 이슈 전체 해결(`b833652`), README·TODO·노션 동기화까지 정리했습니다.

---

## 2. 작업 내용

### 2-1. Phase 2 — MttVDD 실환경 검증 및 독립 바탕화면 셸 보강 (`3560fd0`, `cc17067`)
- **가상 모니터 전용 강제 옵션 (`requireVirtualDisplay`)**: `MonitorEnumerator`, `SessionController`, 데몬, 웹 제어판(`:28500`), TestHost HUD를 연동해 가상 디스플레이가 없을 때 물리 모니터로 폴백되지 않도록 차단했습니다.
- **MttVDD 실환경 검증 완료**: `Virtual Driver Control v2.0.1` / `MttVDD 26.12.3.103`(`ROOT\DISPLAY\0000`, `D3D12SwapChain=true`) 환경에서 발생하던 IddCx 확장 불가 이슈가 NVIDIA 드라이버 `616.64`의 회귀 버그(`[6674464]`)임을 확인했고, **`621.47` (`32.0.16.2147`)** 업데이트로 해결했습니다.
- **독립 바탕화면 셸(`DesktopShellWindow`) 개선**: 작업표시줄 정책(`coverTaskbar`: 전체화면 `desktopRect` vs `rcWork`), `IFileOpenDialog` 기반 배경화면 선택 및 종횡비 유지 크롭 렌더링, 다중 선택/사각 드래그/다중 이동/그리드 스냅/안전한 휴지통 삭제, 아이콘 줄바꿈을 반영했습니다.
- **데몬 자동화 테스트 편입**: `tests/test_daemon.ps1`을 저장소에 정식 편입해 `MountDisplayRequest(requireVirtual=true)` 포함 **`PASSED=41 / FAILED=0`**을 확인했습니다.

### 2-2. Phase 3 — 하이브리드 ScriptHookV + DX12 RT 트래커/인스펙터 (`e64f9dc`)
- **동적 `ScriptHookV.dll` 브리지 (`scripthook_bridge.{hpp,cpp}`)**: 컴파일 타임 SDK `.lib` 의존 없이 MSVC x64 mangled export를 런타임 바인딩하고, 모든 네이티브 호출을 `ScriptMain()` 스레드에 격리했습니다. `NETWORK_IS_SESSION_STARTED` 감지 시 즉시 세션을 해제하며, 미설치 환경에서는 DX12 + `F9` 인스펙터 폴백으로 동작합니다.
- **DX12 오프스크린 RT 트래커 (`dx12_rt_tracker.{hpp,cpp}`)**: `Present`[8], `ResizeBuffers`[13], `ExecuteCommandLists`[10], `CreateRenderTargetView`[20], `ResourceBarrier`[26], `OMSetRenderTargets`[46] 6개 DX12 vtable 훅으로 TV 후보 RT를 추적하고 `gta5e_tv_profile.json` 자동 매칭/저장을 지원합니다.
- **`F9` ImGui RT 인스펙터 (`dx12_inspector.{hpp,cpp}`)**: 기본 숨김 상태로 실시간 후보 RT 테이블, `Lock`/`Save`, `Bypass RP Check (Debug)`, `Probe tvscreen`, `Dump RTs to Log`를 제공합니다.
- **배포 스크립트**: `scripts/deploy_gta5e.ps1`로 게임 버전 및 `ScriptHookV.dll` / ASI 로더 사전 점검 후 `SantosDesk.Adapter.GTA5E.asi`를 배포합니다.

### 2-3. 인게임 3D TV 가상 모니터 출력·카메라 고정·캐릭터 숨김 (`6a39279`)
- **TV 채널 네이티브 해시 수정**: 잘못된 `SET_TV_CHANNEL` 해시로 발생하던 ScriptHookV 크리티컬 오류를 검증된 해시(`0xBAABBB23EB6E484E`)로 수정했습니다.
- **16슬롯 회전 RTV 디스크립터 힙 확장 (`tv_blit_renderer.{hpp,cpp}`)**: 단일 커맨드 리스트 내에서 여러 링버퍼 타깃에 블릿할 때 단일 RTV 슬롯이 덮어써지던 문제를 16슬롯 회전 힙으로 해결했습니다.
- **TV 후보 FBO 유지 및 프로브 옵션 (`dx12_rt_tracker.{hpp,cpp}`, `dx12_inspector.{hpp,cpp}`)**: TV가 꺼지면서 `OMSetRenderTargets` 바인딩이 끊겨 부팅 바가 멈추던 문제를 막기 위해 `512×256` / `512×512` 후보 RT를 `OnResizeBuffers()` / `Shutdown()` 전까지 유지하도록 수정하고, `Probe ALL 512x256/512` 옵션을 추가했습니다.
- **원버튼 전환·카메라 고정·캐릭터 숨김 확인 (`scripthook_bridge.{hpp,cpp}`)**:
  - `F8` 원버튼 전환 및 `HIDE_HELP_TEXT_THIS_FRAME` 매 프레임 호출로 기존 안내문구·반복 효과음 간섭을 제거했습니다.
  - 현재 TV/게임플레이 카메라의 위치·회전·FOV를 `DEFAULT_SCRIPTED_CAMERA`로 복제·고정한 뒤 단일 `E` 펄스로 기본 TV 스크립트를 종료해 TV 메시에 시야를 유지합니다.
  - 세션 중 기본 TV 스크립트 종료로 다시 보이던 플레이어 캐릭터를 스토리 모드에서 확실히 동작하는 **`SET_ENTITY_VISIBLE(ped, false, false)`**(`0xEA1C610A04DB6BBB`)로 숨기고, 종료/온라인 전환 시 자동 복구되도록 수정해 **인게임 적용을 확인**했습니다.

```cpp
// scripthook_bridge.cpp — 고정 TV 카메라 활성 중 로컬 플레이어 캐릭터·미니맵 동시 숨김 및 복구
if (lockedCamHandle_ != 0 && ped != 0) {
    if (!pedHiddenByUs_ || hiddenPedHandle_ != ped) {
        pedHiddenByUs_ = true;
        hiddenPedHandle_ = ped;
        SANTOS_LOG_INFO("[SHV] Hiding player ped and radar while TV camera is locked (ped=%d)", ped);
    }
    InvokeNative<void>(fnNativeInit_, fnNativePush64_, fnNativeCall_,
                       natives::kSetEntityVisible, ped, false, false);
    InvokeNative<void>(fnNativeInit_, fnNativePush64_, fnNativeCall_,
                       natives::kDisplayRadar, false);
    InvokeNative<void>(fnNativeInit_, fnNativePush64_, fnNativeCall_,
                       natives::kHideHudAndRadarThisFrame);
}
```

- **포커스 가드 보강 (`focus_input_guard.{hpp,cpp}`, `session_controller.cpp`)**: `user32!SetCursorPos`, `user32!SetPhysicalCursorPos`, `user32!ClipCursor` 훅(1회성 진단 로그 포함)과 `AttachThreadInput` 기반 `RestoreGameFocus()`를 추가했습니다.

### 2-4. 인게임 후속 이슈 전체 해결 및 UX 보강 (`b833652`)
- **마우스 좌측 갇힘 해결 및 종료 시 커서 자동 복귀 (`desktop_shell_window.cpp`, `daemon/main.cpp`, `focus_input_guard.cpp`, `session_controller.cpp`)**:
  - `Alt+Tab`으로 다른 창에 포커스를 넘기면 마우스가 풀린다는 단서로, `DesktopShellWindow`의 `WS_EX_NOACTIVATE` 때문에 `GTA5_Enhanced.exe`가 OS 포그라운드(DirectInput8/마우스 캡처)를 계속 점유하던 원인을 특정했습니다.
  - `WS_EX_NOACTIVATE`를 제거하고 `ActivePc` 진입 시 `AllowSetForegroundWindow(ASFW_ANY)` + `ActivateForInput()`으로 포그라운드를 가상 데스크톱 셸로 자동 핸드오프했습니다.
  - 추가로 `GetRawInputData` / `GetRawInputBuffer` / `win32u!NtUserSetCursorPos` 훅과 `DISABLE_ALL_CONTROL_ACTIONS`를 적용했고, 컴퓨터 모드 종료 시 `RestoreGameFocus()`가 마우스 커서를 GTA 창 중앙으로 강제 복귀하도록 보강했습니다.
- **TV 화면 글씨 가독성 개선 (`tv_blit_rcas_ps.hlsl` + MttVDD 2:1 정수 배율)**:
  - 인게임 3D 조명·유리 반사·블룸 효과를 100% 유지하기 위해 백버퍼 직결 오버레이를 배제하고, `tv_blit_rcas_ps.hlsl`에 **4×4 텐트 슈퍼샘플링 다운스케일**(`ratio > 1.35f` 시 적용)을 구현했습니다.
  - MttVDD 해상도를 `512×256` TV FBO의 정확한 2:1 정수 배율인 **`1024×512 @ 60Hz (배율 100%)`**로 맞춰 텍스트 뭉개짐을 크게 줄였습니다. (`Virtual Driver Control v2.0.1`의 `1025×513 / 110%` 표시는 UI 반올림 오차이며 Windows 실제 출력 `1024×512 / 100%` 확인)
- **창 자동 배치·포커스된 기존 창 호출 및 종료 시 원복 (`desktop_shell_window.{hpp,cpp}`)**:
  - `SetWinEventHook`(`EVENT_OBJECT_SHOW`, `EVENT_SYSTEM_FOREGROUND`) 기반 활성 창 엔포서를 구현하고 런처/스플래시 추적 시간을 12초로 확장했습니다.
  - 새로 열리는 창뿐만 아니라 **이미 켜져 있던 프로그램도 포커스(`EVENT_SYSTEM_FOREGROUND`)를 주면 가상 모니터 위로 자동 이동**하도록 확장했습니다(`Alt+Tab` 스위처·시작 메뉴·트레이 팝업·최소화 창·GTA 본체는 제외).
  - 끌어온 기존 창의 원래 모니터·크기(`WINDOWPLACEMENT`)를 저장해 두었다가 컴퓨터 모드 종료 시 원래 모니터로 자동 복원합니다.
- **`ERR_GFX_STATE` 방지 및 ScriptHookV 네이티브 해시 교정 (`dx12_rt_tracker.{hpp,cpp}`, `dx12_inspector.cpp`, `dx12_hook.cpp`, `scripthook_bridge.cpp`)**:
  - `Dx12RtTracker`에서 `Lock`/`SavedProfile`/자동 탐지 모두 **단일 타겟 Blit**만 수행하도록 제한하고, `ResourceBarrier` 상태 추적(`COMMON`/`RENDER_TARGET`/`PIXEL_SHADER_RESOURCE`/`ALL_SHADER_RESOURCE`만 허용, `BEGIN_ONLY` 스플릿 배리어·비영 서브리스 제외)과 `NoSignal` 시 만료 RT 정리를 추가해 `ERR_GFX_STATE`를 방지했습니다.
  - `F9` 인스펙터 `Score` 컬럼에 `[TV:N]` 프로브 히트 카운트를 추가했습니다.
  - `HIDE_HUD_AND_RADAR_THIS_FRAME` 오타 해시(`0x719FF505F097A50D` → **`0x719FF505F097FD20`**)와 `DISABLE_ALL_CONTROL_ACTIONS` 오적용 해시(`0xFE99B66D079CF6BC` → **`0x5F4B6931816E599B`**)를 공식 Day-1 해시로 수정했습니다.
- **미니맵 동시 숨김 및 바탕화면 `ESC` 버그 수정**:
  - 캐릭터를 숨길 때 `DISPLAY_RADAR(false)` + `HIDE_HUD_AND_RADAR_THIS_FRAME()`을 함께 호출하고 종료 시 `DISPLAY_RADAR(true)`로 복구했습니다.
  - 가상 바탕화면 우클릭 등으로 포커스가 빠진 상태에서 `ESC` 입력 시 컴퓨터 모드가 꺼지던 `WM_KEYDOWN(VK_ESCAPE)` 동작을 제거하고 선택 해제만 수행하도록 수정했습니다.
- **TV 바깥 하얀 점(fireflies) 원인 규명**:
  - 인게임에서 레이 트레이싱을 비활성화하자 벽/선반의 격자형 하얀 점이 완전히 사라짐을 확인했습니다. GTA V Enhanced의 **RTGI / RT 반사**가 순백 고대비 UI가 포함된 `tvscreen`을 자체 발광 광원으로 샘플링하며 생기는 fireflies 아티팩트로 확정했습니다.

### 2-5. 문서 및 노션 동기화
- `README.md`, `docs/TODO.md` 및 노션 `SantosDesk` 문서를 기준 커밋(`b833652`, 2026-12-23)에 맞춰 최신화하고, Phase 3 완료 항목과 Phase 3.5 선택 개선 항목을 반영했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| Debug x64 빌드 (`Core`, `TestHost`, `Adapter.GTA5E`, `Daemon` 컴파일) | 통과 (오류 0, 경고 0) |
| `tests/test_daemon.ps1` (MttVDD `requireVirtual=true` 포함) | 통과 (`PASSED=41 / FAILED=0`) |
| `scripts/deploy_gta5e.ps1` (`GTA5_Enhanced.exe 1.0.1158.16`) | 배포 완료 |
| 인게임 3D TV 가상 모니터 출력 (`512×256 BGRA8`) 및 `ERR_GFX_STATE` 미발생 | 확인 완료 |
| `F8` 직후 마우스 자유 이동 및 종료 시 GTA 창 중앙 커서 복귀 | 확인 완료 |
| 바탕화면 우클릭 후 `ESC` 입력 시 컴퓨터 모드 유지 | 확인 완료 |
| TV 시점 카메라 고정 및 캐릭터·미니맵 동시 숨김/복구 | 확인 완료 |
| `1024×512 @ 100%` + 4×4 다운스케일 글씨 가독성 개선 | 확인 완료 |
| 새 창·포커스된 기존 창 가상 모니터 자동 이동 및 종료 시 원복 | 구현 완료 |
| TV 바깥 하얀 점 원인 규명 (레이 트레이싱 해제 시 미발생) | 확인 완료 |

---

## 4. 남은 과제 (후속 TODO)

- [ ] UI 개선
- [ } 화면 표시 후 이동 기능 추가
