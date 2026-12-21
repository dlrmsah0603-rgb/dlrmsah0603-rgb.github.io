---
title: SantosDesk 개발기 (GTA5 인핸스드 모드)
date: 2026-12-22 02:03:00 +0900
categories: [Projects, SantosDesk]
tags: [mod, cpp, dx12, gtav, win32, mttvdd, scripthookv]
---

# [SantosDesk] 《GTA V 인핸스드》 실내 TV에 진짜 Windows 바탕화면을 — 3계층 모듈러 DX12 가상 데스크톱 모드 개발기

> **Repository**: [dlrmsah0603-rgb/SantosDesk](https://github.com/dlrmsah0603-rgb/SantosDesk)  
> **개발 기간**: 2026.12.19 ~ 2026.12.21 (진행 중)  
> **기술 스택**: C++20, MSVC 2022 x64, CMake (`FetchContent`), DirectX 12, D3D11.4 Desktop Duplication, HLSL SM 6.0 (`dxc.exe`), Direct2D / DirectWrite / WIC, `D3D12MemoryAllocator`, `MinHook`, `Dear ImGui`, `cpp-httplib`, `nlohmann/json`, MttVDD (`IddCx 1.10`), ScriptHookV (런타임 동적 바인딩)

---

## 1. 프로젝트 소개 및 기획 배경

이 프로젝트는 올해 가장 큰 화제를 모은 게임 중 하나인 《GTA VI》 관련 기사를 접하면서 시작되었습니다. [PS5SX2](https://github.com/Swordpdf/PS5SX2)를 활용해 《GTA VI》 게임 속 실내 TV에서 PS2 에뮬레이터를 구동하는 모드가 등장했다는 소식이었습니다.

마침 대학 컴퓨터 그래픽스 수업에서 **FBO(Framebuffer Object)**를 막 배운 직후였기에, 인게임 TV 렌더 타깃에 외부 출력을 얹는 원리가 단번에 눈에 들어왔습니다. 거기서 한 걸음 더 나아가, *"PC판 《GTA V 인핸스드》나 앞으로 출시될 《GTA VI》 PC판에서 같은 원리로 실내 TV 화면(FBO) 위에 **실제 내 Windows 바탕화면을 띄우고 마우스·키보드로 그대로 조작할 수 있다면** 어떨까?"* 하는 아이디어로 **SantosDesk**를 시작하게 되었습니다.

단순히 게임 창 위에 오버레이를 얹는 방식이나 브라우저 뷰를 띄우는 방식은 몰입감도 떨어지고 실제 PC 앱을 자유롭게 쓰기 어렵습니다. 반대로 게임 프로세스 안에 OS 제어·모니터 설정·UI 로직을 한꺼번에 밀어 넣으면, 게임이 크래시 날 때 마우스 커서가 갇힌 채 풀리지 않거나 가상 모니터가 방치되는 등 치명적인 부작용이 생깁니다.

**SantosDesk**는 이 문제를 해결하기 위해 처음부터 **3계층 모듈러 아키텍처**로 설계한 Windows 11 x64 / DirectX 12 가상 데스크톱 모드입니다.

- **OS·데스크톱 제어(Layer 1)**는 별도 데몬(`SantosDesk.Daemon.exe`)으로 완전히 분리해, 게임 크래시 시에도 워치독이 커서 가두기(`ClipCursor`)와 가상 디스플레이(MttVDD)를 안전하게 회수합니다.
- **실제 Windows 바탕화면은 절대 건드리지 않고**, `%USERPROFILE%\SantosDesk_Desktop` 폴더에만 바인딩되는 전용 `HWND_BOTTOM` 독립 셸을 가상 모니터에 띄웁니다.
- **캡처·렌더링·입력 제어(Layer 2)**는 범용 DX12 정적 라이브러리(`SantosDesk.Core.lib`)로 분리해, 추후 **《GTA VI》 PC판 이식**이나 **`HDMI 1 / Console`(Libretro 에뮬레이터)** 확장 시 게임 어댑터(Layer 3)만 교체할 수 있도록 만들었습니다.

---

## 2. 현재까지의 개발 결과 (핵심 기능 & 아키텍처)

### 2.1. 아키텍처: 3계층 모듈러 파이프라인 (OS 데몬 · DX12 코어 · 게임 어댑터)

프로젝트는 공통 프로토콜(`shared/`) 위에 `daemon/` · `core/` · `adapters/gta5_enhanced/` 3개 계층과 게임 없이 전체 흐름을 검증하는 독립 DX12 호스트(`testhost/`)로 구성됩니다.

```text
[ Layer 1: SantosDesk.Daemon.exe (OS / 독립 바탕화면 / 웹 제어판 :28500) ]
  ├─ MttVddController (SetupAPI/cfgmgr32) + MonitorEnumerator (가상→보조→주 폴백 / requireVirtualDisplay)
  ├─ DesktopShellWindow (%USERPROFILE%\SantosDesk_Desktop, Direct2D/DW/WIC, HWND_BOTTOM)
  └─ ProcessWatchdog (타겟 PID·IPC 단절 감시 → ClipCursor 해제 + VDD 언마운트)
        ▲
        │  Named Pipe (\\.\pipe\SantosDesk_IPC, OVERLAPPED 4바이트 Length-Prefixed JSON)
        ▼
[ Layer 2: SantosDesk.Core.lib (범용 DX12 코어 / 상태 머신 소유) ]
  ├─ DesktopDuplicationSource (D3D11.4 + NT 공유 핸들/펜스 Zero-Copy + 하드웨어 커서 추적)
  ├─ TvBlitRenderer (D3D12MA + SM 6.0 FSR RCAS / 회전·종횡비 보정 / HDR10·sRGB / RT 배리어 보호)
  ├─ FocusAndInputGuard (Always Focused, MaintainClipCursor, MinHook XInput 2단계 콤보, Ctrl+Alt+F8)
  └─ SessionController (NO_SIGNAL → BOOTING[위장 로딩+VRAM Trim] → ACTIVE_PC → SHUTTING_DOWN)
        ▲
        │  IGameAdapter 인터페이스
        ▼
[ Layer 3: SantosDesk.Adapter.GTA5E.asi / SantosDesk.TestHost.exe ]
  ├─ AntiCheatGuard (-nobattleye 필수, BattlEye·NETWORK_IS_SESSION_STARTED 감지 시 즉시 중단)
  ├─ ScriptHookBridge (동적 런타임 바인딩: 엄격한 RP 흐름, 프롬프트, 스트리밍 스로틀/프리웜)
  └─ Dx12Hook + Dx12RtTracker + F9 ImGui Inspector (6개 DX12 훅, 비소유 RT 추적, 프로필 자동 매칭)
```

- **`shared/`**: `SessionState`, `RuntimeConfig`, `DisplayTargetInfo`, `SharedTextureView` 공통 타입, `FILE_FLAG_OVERLAPPED` 기반 Named Pipe JSON 프레이밍(`ipc_protocol.hpp`), `IVideoSource` · `IGameAdapter` 인터페이스, IDA 스타일 `PatternScanner`, 스레드 안전 `Logger`를 정의합니다.
- **`daemon/` (`SantosDesk.Daemon.exe`)**: MttVDD 제어, 모니터 탐색, 프로세스 워치독, 독립 바탕화면 셸, 로컬 HTTP 제어판(`http://localhost:28500`), 시스템 트레이 아이콘을 담당합니다.
- **`core/` (`SantosDesk.Core.lib`)**: D3D11.4↔DX12 Zero-Copy 캡처, SM 6.0 셰이더 블릿, Always Focused·커서 가두기·XInput 2단계 콤보, VRAM Trim, 위장 로딩(Disguised Loading) 상태 머신을 담당합니다.
- **`testhost/` (`SantosDesk.TestHost.exe`)**: 1280×720 오프스크린 TV FBO와 가상 TV 뷰포트, Dear ImGui 디버그 패널을 갖춘 독립 DX12 검증 앱입니다.
- **`adapters/gta5_enhanced/` (`SantosDesk.Adapter.GTA5E.asi`)**: 《GTA V 인핸스드》 오프라인 싱글플레이 전용 하이브리드 어댑터(동적 `ScriptHookV.dll` 브리지 + DX12 6개 훅 + `Dx12RtTracker` + `F9` ImGui RT 인스펙터)입니다.

### 2.2. 주요 구현 기능 요약

| 영역 | 구현된 핵심 기능 |
| :--- | :--- |
| **OS 데몬 & VDD (`daemon/`)** | • `IVirtualDisplayDriver` 추상화 + `MttVddController`(SetupAPI/`cfgmgr32`, `option.txt` 갱신 및 신버전 `vdd_settings.xml` 진단, 마운트 후 토폴로지 1.5초 폴링·실패 시 자동 언마운트)<br>• `MonitorEnumerator`: 가상 모니터 → 보조 모니터 → 단일 모니터 폴백 탐색 및 물리 모니터 폴백을 원천 차단하는 `requireVirtualDisplay` 옵션<br>• `ProcessWatchdog`: 타겟 종료·크래시·IPC 단절 시 `ClipCursor(nullptr)` 복구 및 VDD 자동 해제<br>• `LocalConfigServer`(`:28500`) + 시스템 트레이(`Shell_NotifyIconW`): RCAS·HDR10·VRAM Trim·`requireVirtualDisplay`·`coverTaskbar`·배경화면·감지된 디스플레이 목록·`PC 끄기`/`비상 커서 해제`/`데몬 종료` 실시간 제어 |
| **독립 바탕화면 셸 (`DesktopShellWindow`)** | • `%USERPROFILE%\SantosDesk_Desktop` 전용 `HWND_BOTTOM` 셸(Direct2D/DirectWrite/WIC, `ReadDirectoryChangesW` 실시간 감시, `layout.json` 자동 저장)<br>• `DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2` + `ClientPxToDip` 1:1 DPI 정렬, 화면 범위 밖 아이콘 자동 다음 열 줄바꿈(`isInBounds`)<br>• 최초 실행 시 기존 Windows 바탕화면(`Desktop`/`PublicDesktop`) 아이콘 자동 가져오기(원본 보존 경량 `.lnk` 생성), 실행한 탐색기·앱 창을 대상 가상 모니터 중앙으로 자동 배치<br>• 작업표시줄 정책(`coverTaskbar`: 전체화면 `desktopRect` vs 작업표시줄 유지 `rcWork` 실시간 전환), 배경화면 선택 UI(`IFileOpenDialog` + 웹 UI, aspect-fill 중앙 크롭), 다중 선택(`Ctrl+클릭`/`Ctrl+A`/러버밴드)·다중 드래그 스냅·안전한 휴지통 삭제(`PC 끄기` 아이콘 및 폴더 외부 경로 보호) |
| **DX12 코어 (`core/`)** | • `DesktopDuplicationSource`: 동일 LUID D3D11.4 + `IDXGIOutputDuplication` + NT 공유 핸들/펜스 Zero-Copy, 세로/회전(`ROTATE90`/`180`/`270`) 스캔아웃 크기 자동 스왑·동적 재생성, 하드웨어 커서 모양/좌표 추적<br>• `TvBlitRenderer` + HLSL SM 6.0(`dxc.exe` 오프라인 컴파일): Linear 축소 + FSR RCAS 샤프닝 + HDR10(Rec.2020 PQ)/sRGB + 회전/종횡비 유지(필러박스/레터박스) + 커서 합성 + RT 배리어 상태 추적/원복<br>• `FocusAndInputGuard`: Always Focused 서브클래싱, `MaintainClipCursor()` 프레임별 커서 가두기 유지, MinHook `XInputGetState` 차단 + 패드 2단계 콤보(`LB+RB+Back` 탭=일시 복귀 / 1.5초 홀드=완전 종료), `Ctrl+Alt+F8` 비상 탈출<br>• `SessionController`: `NO_SIGNAL` → `BOOTING`(부팅 애니메이션 + `IDXGIDevice3::Trim()` + 디스플레이 마운트) → `ACTIVE_PC` → `SHUTTING_DOWN`(레이아웃 저장 + 언마운트 + 프리웜) |
| **GTA V Enhanced 어댑터 (`adapters/gta5_enhanced/`)** | • `AntiCheatGuard`: `-nobattleye` 필수 확인, BattlEye 모듈/프로세스 및 `NETWORK_IS_SESSION_STARTED` 온라인 세션 감지 시 즉시 중단·언로드<br>• `ScriptHookBridge`: 컴파일 타임 SDK `.lib` 없이 `ScriptHookV.dll` MSVC x64 mangled export 6종 동적 바인딩(미설치 시 DX12 + `F9` 폴백), 모든 네이티브 호출 `ScriptMain()` 파이버 격리<br>• 엄격한 RP 흐름: 실내 소파 착석 + TV ON → `H`(`HDMI 2 / PC` 전환 + GTA TV 음소거) → `E`/`F8`(가상 PC 부팅), 일어서면 자동 복귀 및 음량 복원; 오픈월드 스트리밍 스로틀(`SET_REDUCE_*_MODEL_BUDGET`, 밀도 배율 `0.0f`) 및 종료 시 `NEW_LOAD_SCENE_START_SPHERE` 프리웜<br>• `Dx12Hook` + `Dx12RtTracker` + `Dx12Inspector`(`F9`): 검증된 6개 DX12 vtable 훅, 비소유 오프스크린 RT 추적, `gta5e_tv_profile.json` 저장·자동 매칭, `F9` 실시간 후보 RT 테이블 및 개발용 `Bypass RP Check` |

---

## 3. 타임라인으로 보는 개발 여정 (2026.12)

### Phase 1. 3계층 모듈러 아키텍처 스캐폴딩 & 첫 빌드 (2026.12.19)
- **초기 구축 (`0773fa9`)**: C++20 MSVC 2022 x64 CMake 프리셋, `FetchContent` 의존성(`D3D12MA`, `MinHook`, `nlohmann/json`, `cpp-httplib`, `Dear ImGui`), Windows SDK `dxc.exe` SM 6.0 오프라인 셰이더 파이프라인을 구성했습니다.
- **전체 4개 타겟 + TestHost**: `shared/`, `daemon/`, `core/`, `testhost/`, `adapters/gta5_enhanced/` 60개 파일(+7,291줄)을 한 번에 구성해 Debug x64 `/W4` **오류 0 / 경고 0**으로 빌드하고, 데몬 HTTP API 스모크 테스트까지 마쳤습니다. (업스트림 `minhook v1.3.3`에 `CMakeLists.txt`가 없어 C 언어를 활성화하고 `santos_minhook` 타겟을 직접 정의해 해결)

### Phase 1 안정화. 실환경 런타임 버그 전수 수정 (2026.12.20)
- **데몬·코어 안정화 (`124bc16`)**: 실제 듀얼 모니터(`4K 160Hz` + 세로 `1080×1920 60Hz`) 환경에서 `Daemon` + `TestHost`를 수동 테스트하며 발견한 핵심 런타임 이슈를 모두 수정했습니다.
  - Named Pipe `FILE_FLAG_OVERLAPPED` 비동기 전환으로 웹 UI ↔ IPC 데드락 제거
  - 세로 모니터(`ROTATE90`) 스캔아웃 크기 자동 스왑·동적 텍스처 재생성 및 셰이더 UV 회전·종횡비 보정
  - IPC 푸시 메인 스레드 디스패치 + GPU 150ms 드레인 후 공유 리소스 해제, 종료 시 COM 팩토리 명시 해제로 `0xC0000005` 크래시 제거
  - Per-Monitor DPI 1:1 정렬, 최초 실행 기존 바탕화면 아이콘 15개 자동 가져오기, 탐색기/앱 창 대상 모니터 자동 배치, 시스템 트레이 및 웹 `데몬 종료` 버튼 추가

### Phase 2. VDD 강제 옵션, 독립 바탕화면 UX, 자동화 테스트 & MttVDD 실환경 검증 (2026.12.21)
- **Phase 2 기능 구현 & 테스트 편입 (`3560fd0`)**: `requireVirtualDisplay`, 작업표시줄 정책(`coverTaskbar`), 배경화면 선택 UI, 다중 아이콘 선택/드래그/휴지통 삭제를 구현하고, 임시 테스트를 저장소 정식 스크립트(`tests/test_daemon.ps1`)로 편입해 **41개 자동화 테스트 전체 통과**를 확보했습니다.
- **MttVDD 실환경 설치 & NVIDIA 버그 돌파 (`cc17067`)**: `Virtual Driver Control v2.0.1` / `MttVDD 26.12.3.103` 설치 후 겪은 가상 모니터 미연결 원인이 **NVIDIA 드라이버 `616.64`의 IddCx 회귀 버그(`[6674464]`)**임을 로그·API 진단으로 규명하고, `621.47` 업데이트로 해결해 `MountDisplayRequest(requireVirtual=true)` 실환경 통과(`41/41`)를 달성했습니다. 이어 MttVDD + TestHost 실화면 테스트 중 발견한 작업표시줄 팝업·커서 탈출·아이콘 잘림 3종 버그까지 수정해 최종 정상 동작을 확인했습니다.

### Phase 3. GTA V Enhanced 하이브리드 어댑터 구현 (2026.12.21)
- **하이브리드 어댑터 구축 (`e64f9dc`)**: 로컬 설치본(`C:\Program Files\Epic Games\GTAVEnhanced\GTA5_Enhanced.exe`, `1.0.1158.16`, `sl.interposer.dll` 포함)을 확인한 뒤, 패치 내성이 높은 **동적 `ScriptHookV.dll` 브리지 + DX12 6개 vtable 훅 + `Dx12RtTracker` + `F9` ImGui RT 인스펙터** 구조와 배포 스크립트(`scripts/deploy_gta5e.ps1`)를 구현했습니다.
- 4개 타겟 모두 `/W4` **오류 0 / 경고 0**으로 빌드되고, `tests/test_daemon.ps1` 회귀 테스트도 `PASSED=41 / FAILED=0`으로 통과했습니다.

---

## 4. 개발 중 마주한 핵심 트러블슈팅 & 설계 회고

### ① 동기식 Named Pipe 데드락과 GPU Use-After-Free
- **문제**: 초기 Named Pipe IPC가 `FILE_FLAG_OVERLAPPED` 없이 동기식 양방향 파이프로 열려 있어, `ReadFile` 대기 상태에서 웹 UI(`/api/config`, `/api/action`)나 바탕화면 `PC 끄기` 아이콘이 `WriteFile`을 호출하면 무한 대기에 빠졌습니다. 또한 IPC 리더 스레드에서 `RequestPowerOff()`를 직접 호출하면서 GPU가 참조 중인 공유 DX12 텍스처·펜스를 즉시 해제하는 Use-After-Free 위험이 있었고, 데몬 종료 시 `CoUninitialize()` 이후 `DesktopShellWindow`의 COM `ComPtr` 소멸자가 실행되며 `0xC0000005` 크래시가 발생했습니다.
- **해결**: `WriteExact`/`ReadExact`, `ConnectNamedPipe`, `CreateFileW`를 모두 `FILE_FLAG_OVERLAPPED` + 이벤트 대기로 전환했습니다. IPC 푸시는 `pending*` 원자 플래그를 통해 메인 스레드 `Tick()`으로 넘기고 `ClearBoundSource()` 후 150ms 드레인 뒤 공유 리소스를 해제하도록 정리했으며, `DesktopShellWindow::Shutdown()`에서 `wicFactory_` 등 모든 COM 포인터를 명시적으로 `Reset()`해 `ExitCode=0` 정상 종료를 확보했습니다.

### ② 세로/회전 모니터(`ROTATE90`)에서 검은 화면에 마우스만 보이던 문제
- **문제**: 보조 모니터(`\\.\DISPLAY2`)가 세로 `1080×1920`(`DXGI_MODE_ROTATION_ROTATE90`)일 때 `DesktopDuplicationSource`가 `ModeDesc` 기준 `1080×1920` 공유 텍스처를 생성한 반면, `AcquireNextFrame`은 회전 전 스캔아웃 버퍼(`1920×1080`)를 반환해 `CopyResource`가 조용히 실패했습니다. 결과적으로 바탕화면은 검게 나오고 하드웨어 커서 오버레이만 떠다니는 증상이 나타났습니다.
- **해결**: `SharedTextureView`에 논리 해상도(`desktopWidth`/`desktopHeight`)와 `rotation`을 분리해 전달하고, 회전 시 스캔아웃 크기 자동 스왑 + 프레임별 `D3D11_TEXTURE2D_DESC` 불일치 감지 시 공유 텍스처 동적 재생성(`RecreateSharedTextureOnly`)을 넣었습니다. 셰이더(`tv_blit_rcas_ps.hlsl`)에는 `DesktopToTexUv()` 회전 보정과 종횡비 유지(필러박스/레터박스)를 추가해 세로·가로 어떤 모니터든 정확히 출력되도록 해결했습니다.

### ③ MttVDD 가상 모니터가 즉시 "연결 끊기"로 복귀 — NVIDIA `616.64` 버그 `[6674464]`
- **문제**: MttVDD(`26.12.3.103`)를 설치해 `Virtual Display Driver`(`ROOT\DISPLAY\0000`)와 `1920×1080@60Hz` 등 18개 모드가 정상 노출되는데도, Windows 디스플레이 설정에서 3번 가상 모니터를 **“디스플레이 확장”**으로 바꾸면 즉시 **“이 디스플레이 연결 끊기”**로 되돌아갔습니다. `SETGPU "NVIDIA GeForce RTX 5080"`, `<D3D12SwapChain>false</D3D12SwapChain>`, 재부팅 모두 효과가 없었습니다.
- **진단 & 해결**: Win32 API로 직접 확인해보니 `ChangeDisplaySettingsEx(CDS_TEST)`는 `-1 (DISP_CHANGE_FAILED)`를 반환했고, `SetDisplayConfig(SDC_APPLY)`는 **`rc=0` (성공)**을 반환한 직후에도 `Flags=0x0`으로 롤백되었습니다. 결정적으로 MttVDD 디버그 로그(`log_2026-12-21.txt`)에서 어댑터 초기화는 `Errors: 0 / PASSED`인데 **`AssignSwapChain` / `CommitModes` 콜백 자체가 한 번도 호출되지 않음**을 확인했습니다. 원인은 RTX 5080 + HAGS 환경의 **NVIDIA GeForce 드라이버 `616.64` (`32.0.16.1664`) IddCx 회귀 버그(`[6674464]`)**였고, **`621.47` (`32.0.16.2147`)**로 업데이트 후 `<D3D12SwapChain>true</D3D12SwapChain>`을 원복하자 즉시 정상 확장되며 `MountDisplayRequest(requireVirtual=true)`까지 통과했습니다.

### ④ MttVDD + TestHost 실화면에서 잡은 작업표시줄·커서 탈출·아이콘 잘림
- **문제**: 실제 가상 모니터를 TestHost TV에 띄워 클릭해보니 (1) 클릭 순간 `Shell_SecondaryTrayWnd`(보조 작업표시줄)가 위로 올라오고, (2) 그 직후 마우스 커서가 가상 모니터 밖으로 탈출하며, (3) 아이콘들이 아래로 쭉 내려가면서 하단에서 잘렸습니다.
- **해결**:
  1. `DesktopShellWindow`의 `WM_LBUTTONDOWN`에서 호출하던 `SetForegroundWindow(hwnd); SetFocus(hwnd);`가 `HWND_BOTTOM` 셸에 포커스를 주면서 보조 작업표시줄을 띄우고 `TestHost`의 `ClipCursor`를 깨뜨리고 있었으므로 제거했습니다.
  2. `FocusAndInputGuard::MaintainClipCursor()`를 추가해 `ACTIVE_PC` 동안 매 프레임 `GetClipCursor`를 확인하고 영역을 유지하도록 수정했습니다(`Ctrl+Alt+F8` / `F8`로 즉시 해제).
  3. 이전 세로 모니터(`1080×1920`)에서 저장된 `layout.json` 좌표가 `1920×1080`(전역 165% 배율) 범위를 벗어나던 문제를 `ReloadItems()`의 `isInBounds()` 검사로 해결해 범위 밖 아이콘이 다음 열로 자동 줄바꿈되도록 고쳤습니다.

### ⑤ PowerShell 5.1 자동화 테스트 `[string]$Body = $null` 함정
- **문제**: `tests/test_daemon.ps1` 첫 실행 시 `GET /api/status` 요청에서 `"Cannot send a content-body with this verb-type."` 예외가 발생했습니다. Windows PowerShell 5.1에서는 `[string]$Body = $null` 파라미터가 빈 문자열 `""`로 강제 변환되어 `$null -ne $Body` 조건이 `GET` 요청에서도 참이 되기 때문이었습니다.
- **해결**: 본문 전송 조건을 `$Method -ne "GET" -and $PSBoundParameters.ContainsKey("Body") -and $Body.Length -gt 0`으로 변경해 깔끔하게 해결하고 `41/41` 전체 통과를 확인했습니다.

### ⑥ Phase 3 하이브리드 설계: SDK 없는 동적 ScriptHookV + 비소유 DX12 RT 추적
- **설계 포인트**: GTA V Enhanced 패치마다 깨지는 하드코딩 메모리 오프셋을 피하기 위해, 컴파일 타임 `.lib` 의존 없이 `ScriptHookV.dll`의 MSVC x64 mangled export 6종을 런타임에 바인딩하고 Day-1 네이티브 해시만 사용했습니다. 모든 네이티브 호출은 `ScriptMain()` 파이버에 격리해 DX12 `Present` 스레드 충돌을 원천 차단했습니다.
- **DX12 안전 장치**: `Dx12RtTracker`는 게임 `ID3D12Resource*`를 절대 `AddRef`하지 않는 비소유(Non-owning) 추적으로 `ResizeBuffers` 실패와 VRAM 누수를 막았고, 내부 렌더링 호출(`TvBlitRenderer`, `Dx12Inspector`)은 `ScopedInternalRtvGuard`로 감싸 훅 재진입 오염을 차단했습니다. 또한 `Dx12Inspector`(`F9`)는 `SessionController` 이후 서브클래싱하고 종료 시 먼저 해제하는 **엄격한 LIFO `GWLP_WNDPROC` 복원** 순서를 적용했습니다.

---

## 5. 품질 검증 현황 (2026-12-21 기준)

Phase 3 구현(`e64f9dc`) 완료 시점에 Windows 11 x64 로컬 환경(RTX 5080 `621.47` + MttVDD `26.12.3.103`)에서 빌드, 자동화 테스트, 실화면 검증을 모두 통과했습니다.

- **전체 4개 타겟 빌드 (`Debug x64`, MSVC `/W4`)**: **오류 0 / 경고 0**
  - `build/core/Debug/SantosDesk.Core.lib` (SM 6.0 HLSL 셰이더 3종 오프라인 컴파일 포함)
  - `build/daemon/Debug/SantosDesk.Daemon.exe`
  - `build/testhost/Debug/SantosDesk.TestHost.exe`
  - `build/adapters/gta5_enhanced/Debug/SantosDesk.Adapter.GTA5E.asi`
- **데몬 자동화 통합 테스트 (`tests\test_daemon.ps1`)**: **`PASSED=41 / FAILED=0`**, 데몬 종료 코드 `0`
  - HTTP `/`, `/api/status`, `/api/config`(Phase 2 필드 및 RCAS 클램핑), 잘못된 요청 400 응답, `refresh_displays`
  - 비동기 Named Pipe IPC(`RegisterClient`, `Heartbeat`, 라이브 `ConfigUpdated` / `EmergencyRelease` / `PowerOffRequested` 푸시, `StateChanged` 텔레메트리 반영)
  - `MountDisplayRequest(requireVirtual=true)` 가상 모니터 마운트 확인, 폴백 허용 마운트, `UnmountDisplayRequest`, 원본 `config.json` 복원, `quit_daemon` 5초 내 정상 종료
- **MttVDD + TestHost 실화면 수동 검증**: `Display: Virtual (MttVDD)` 실시간 출력, 클릭 시 작업표시줄 미팝업, 커서 가두기 유지(`Ctrl+Alt+F8` 해제), 아이콘 자동 줄바꿈, 배경화면 및 다중 선택/삭제 정상 작동 확인
- **배포 스크립트 문법 검사 (`scripts/deploy_gta5e.ps1`)**: PowerShell 파서 오류 0 확인

---

## 6. 앞으로의 로드맵

[docs/TODO.md](https://github.com/dlrmsah0603-rgb/SantosDesk/blob/develop/docs/TODO.md) 기준으로 다음 단계를 진행할 예정입니다.

- [ ] **실제 《GTA V 인핸스드》(`1.0.1158.16`, `-nobattleye`) 인게임 통합 테스트**:
  - `C:\Program Files\Epic Games\GTAVEnhanced`에 `ScriptHookV.dll` + `dinput8.dll` 설치 후 `scripts\deploy_gta5e.ps1` 실행
  - 세이프하우스 소파 착석 + TV ON → `H`(`HDMI 2 / PC`) → `E`/`F8` 부팅 → `F9` 인스펙터로 `tvscreen` FBO 확정 및 `gta5e_tv_profile.json` 저장
  - 실제 게임 내 TV 렌더링, `Ctrl+Alt+F8` 비상 탈출, 패드 2단계 콤보 및 오픈월드 스트리밍 스로틀/프리웜 최종 검증
- [ ] **Phase 4 — 장기 확장**:
  - `HDMI 1 / Console`용 `LibretroSource` 구현 (에뮬레이터 코어 연동)
  - 《GTA VI》 PC판 출시 시 Layer 3 어댑터(`adapters/gta6/`) 이식

---

### 마치며

대학 컴퓨터 그래픽스 수업의 FBO 개념과 《GTA VI》 TV 에뮬레이터 기사에서 출발한 아이디어가 3일 만에 3계층 DX12 코어, 독립 바탕화면 셸, MttVDD 실환경 연동, 41개 자동화 테스트, 그리고 GTA V Enhanced 하이브리드 어댑터까지 하나의 파이프라인으로 이어졌습니다. 기능 구현 못지않게 **동기식 Named Pipe 데드락과 세로 모니터 스캔아웃 문제를 실환경에서 잡아낸 경험, Win32 API와 드라이버 디버그 로그로 NVIDIA `616.64` 회귀 버그(`[6674464]`)를 특정해 돌파한 과정, 그리고 컴파일 타임 SDK 없이 안전하게 동작하는 하이브리드 DX12/ScriptHookV 구조를 설계한 일**이 프로젝트 완성도를 끌어올리는 데 가장 큰 밑거름이 되었습니다.
