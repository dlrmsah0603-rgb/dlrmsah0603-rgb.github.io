---
title: "[hanwordcraft] 2026-12-31 개발일지 (구조 분석·P0 버그 5건 수정·resvg 분리·듀얼 H+W 앱 아이콘 교체)"
date: 2026-12-31 05:25:00 +0900
categories: [Projects, hanwordcraft]
tags: [hanwordcraft, WordCraft, Rust, egui, HWP, HWPX, rhwp, 개발일지]
---

# [hanwordcraft] 2026-12-31 개발일지 (구조 분석·P0 버그 5건 수정·resvg 분리·듀얼 H+W 앱 아이콘 교체)

## 1. 오늘의 작업

`hanwordcraft` 전체 아키텍처 점검을 진행하고, 발견된 **P0 버그 5건**을 수정하면서 레거시 `resvg`/`usvg` SVG 래스터 경로를 기본 빌드에서 분리·비활성화했습니다. 이어서 HWP(`H`)와 Word(`W`)를 모두 지원하는 정체성을 살린 **HanWordCraft 전용 듀얼 배지 앱 아이콘**을 제작해 PE 리소스·런타임 창 아이콘·Windows 메타데이터까지 교체하고 릴리스 바이너리를 재빌드했습니다 (로컬 `develop` @ `22b418272`).

1. 전체 구조 분석 및 아키텍처 방향 확정 (HWP 편집기 L6 유지 + `hanwordcraft-hwp` 피처 분리)
2. P0 버그 5건 수정 및 회귀 테스트 추가 (`6a36a7dfb`)
3. 레거시 `resvg`/`usvg` 경로 기본 비활성화(`svg-raster` 옵트인) 및 `wordcraft-cli`에서 `skia-safe` 제거 (`6a36a7dfb`)
4. HanWordCraft 듀얼(`H` + `W`) 앱 아이콘 제작, `build.rs` 리브랜딩 및 릴리스 빌드 (`22b418272`)

---

## 2. 작업 내용

### 2-1. 구조 분석 및 피처 분리 (`6a36a7dfb`)
- **L6(`crates/ui-egui`) 배치 유지**: `HwpSession`과 `HwpEditorState`를 `crates/engine`으로 내리지 않고 `ui-egui`에 유지하기로 결정했습니다. 업스트림 WordCraft와의 병합 충돌 면적을 최소화하면서도 GUI 편집기 요구사항을 독립적으로 관리할 수 있습니다.
- **`hanwordcraft-hwp` 피처 분리**:
  - `native-session = ["rhwp/native-skia"]` (기본)
  - `svg-raster = ["native-session", "dep:resvg"]` (옵트인, 기본 비활성)
  - 루트 `Cargo.toml`에서 `hanwordcraft-hwp = { path = "crates/hanwordcraft-hwp", default-features = false }`로 선언하고, `crates/ui-egui/Cargo.toml`만 `features = ["native-session"]`을 활성화했습니다.
  - 결과적으로 `wordcraft-cli` 의존성 트리에서 `skia-safe`가 빠지고, 기본 GUI 릴리스 바이너리에서도 레거시 `resvg`/`usvg` 코드가 제외되어 실행 파일 크기가 직전 대비 약 **8.7 MB** 줄어들었습니다 (`275,892,736` → `266,792,960` bytes).

### 2-2. P0 버그 5건 수정 (`6a36a7dfb`)

| 번호 | 문제 | 수정 내용 |
| --- | --- | --- |
| **P0-1** | 이미 열린 HWP 문서를 다시 열거나(`alreadyOpen: true`) 경로 없는 `file.open`(`Ctrl+O`) 직후 디스크에서 `HwpSession`을 재로딩해 미저장 편집이 덮어써질 수 있음 | `maybe_attach_hwp_after_command`에 `alreadyOpen`·빈 `path` 가드 추가 |
| **P0-2** | 미저장 새 HWP 문서의 Save As / 닫기 저장 프롬프트(`AfterSave::Closing`) / `ui.fileBrowser(purpose="save")`가 `AfterPick::HwpSaveAs` 별도 경로로 분리되어 동작이 누락됨 | `AfterPick::HwpSaveAs` 제거 후 `hwp_save_as_request()` + `AfterPick::SaveAs`로 통합, 비복사 저장에서 비-HWP 확장자 거부, 저장 시 `note_file_on_disk`·`break_undo_group()` 호출 |
| **P0-3** | Backstage Export(`copy: true`)가 일반 HWP 저장 경로로 흘러가 `.docx`/`.pdf` 등 사본 내보내기가 정상 동작하지 않음 | `hwp_save_command`에서 `copy: true` 분기 추가 — `.pdf`는 네이티브 `export_pdf()`, `.hwp`/`.hwpx`는 `session.path`/`dirty` 비변경 복사, 기타 포맷은 `HwpSession::to_wordcraft_doc()` 메모리 내 직접 변환 후 `wordcraft_engine::io::save_path_with` 저장 |
| **P0-4** | Standard Editor로 전환한 뒤 `.hwp`/`.hwpx` 경로에 일반 저장(`Ctrl+S`) 시 원본 HWP 덮어쓰기 보호가 빠짐 | `legacy_word_path()`가 `!self.is_hwp_mode()`일 때 `.hwp`/`.hwpx`에 대해 `true`를 반환하도록 수정해 Save As로 유도 |
| **P0-5** | 다중 줄 문단 편집 시 `cached_or_query_cursor_rect`가 같은 문단이기만 하면 이전 커서 좌표를 재사용해 `local_edit_dirty_band`가 일부 줄을 놓칠 수 있음 | `cached_cur == cursor` 정확 일치 조건으로 수정, `break_undo_group()` 시 캐시 초기화, `dirty_band`를 `rect_before`·`rect_after`·문단 끝줄(`rect_end`) 합집합으로 계산 (페이지 경계 교차 시 전체 페이지 폴백) |

### 2-3. HanWordCraft 듀얼(`H` + `W`) 앱 아이콘 및 Windows 메타데이터 (`22b418272`)
- 한글(`.hwp`/`.hwpx`)과 워드(`.docx`) 문서를 모두 다루는 특성을 직관적으로 드러내기 위해, 접힌 문서 시트 위에 **스카이 블루 `H` 배지(`#0EA5E9`)**와 **딥 블루 `W` 배지(`#2563EB`)**를 함께 배치한 전용 아이콘을 제작했습니다.
- `assets/app-icon/hanwordcraft.svg`, `hanwordcraft-256.png`, `hanwordcraft.ico`(16~256px 9개 해상도 패킹)를 추가하고 `ATTRIBUTION.md`에 3행을 등록했습니다.
- `apps/wordcraft/build.rs`의 Windows `VERSIONINFO`(`ProductName`, `FileDescription`, `CompanyName`)를 `HanWordCraft`로 맞추고 `hanwordcraft.ico`에 대한 `rerun-if-changed`를 추가했습니다.
- `apps/wordcraft/src/build_channel.rs`(`windows_icon_path(false)`)와 `apps/wordcraft/src/main.rs`(`app_icon()`)를 새 아이콘으로 교체한 뒤 `WORDCRAFT_REQUIRE_WINRES=1 cargo build --release -p wordcraft`로 릴리스 빌드를 완료하고, 바이너리 내 PE `ICON` 리소스와 런타임 임베딩 모두 신규 아이콘으로 교체된 것을 확인했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `cargo tree -p hanwordcraft-hwp --depth 1` / `wordcraft-cli -i skia-safe` / `wasm32` | 통과 (`resvg`/`skia-safe`/`rhwp` 기대대로 분리 확인) |
| `cargo fmt --check` (`hanwordcraft-hwp`, `wordcraft-ui-egui`, `wordcraft`) | 통과 |
| `cargo clippy --no-deps -p hanwordcraft-hwp --all-targets -- -D warnings` (3개 피처 조합) | 통과 (경고 0) |
| `cargo clippy --no-deps -p wordcraft-ui-egui --all-targets -- -D warnings -A clippy::nonminimal_bool` | 통과 (경고 0) |
| `cargo test -p hanwordcraft-hwp` (`--no-default-features` / 기본 / `svg-raster`) | 통과 (5 passed / 20 passed, 1 ignored / 22 passed, 1 ignored) |
| `cargo test -p wordcraft-ui-egui --lib hwp_editor` | 신규 P0 회귀 테스트 4건 포함 18/19 passed (`hard_link` 기존 테스트 1건은 Windows 샌드박스 권한 제약) |
| `file_dialogs` (58/58) · `i18n::audit` (5/5) · `wordcraft-engine` HWP 디스패치 (1/1) | 통과 |
| `cargo xtask layers` (20 crates) · `xtask assets` (438 files) | 통과 |
| `WORDCRAFT_REQUIRE_WINRES=1 cargo build --release -p wordcraft` | 성공 (`target/release/hanwordcraft.exe`, `266,792,960` bytes, `2026-12-31 05:11 KST`) |

- 미실행 항목: `wasm32-unknown-unknown` 실제 컴파일(`rustup` 타깃 미설치로 의존성 트리만 확인), GUI 수동 E2E.

---

## 4. 다음 할 일

- 로컬 `develop` 커밋 2건(`6a36a7dfb`, `22b418272`) 원격 푸시 및 CI 확인
- Windows 탐색기 아이콘 캐시 갱신 후 실제 GUI에서 새 아이콘 및 P0 시나리오(Backstage Export, Standard Editor 전환 저장, 다중 줄 문단 편집) 수동 검증
- P1 후속 과제 검토: `PageRasterWorker` 락 경합 완화 및 `convert.rs` 변환 범위 확장
