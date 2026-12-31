---
title: "[hanwordcraft] 2026-12-31 개발일지 (P0 버그 5건 수정·resvg 분리·듀얼 H+W 앱 아이콘·Word→HWP 직접 변환·1클릭 모드 전환)"
date: 2026-12-31 11:00:00 +0900
categories: [Projects, hanwordcraft]
tags: [hanwordcraft, WordCraft, Rust, egui, HWP, HWPX, rhwp, 개발일지]
---

# [hanwordcraft] 2026-12-31 개발일지 (P0 버그 5건 수정·resvg 분리·듀얼 H+W 앱 아이콘·Word→HWP 직접 변환·1클릭 모드 전환)

## 1. 오늘의 작업

`hanwordcraft` 전체 아키텍처 점검과 **P0 버그 5건** 수정, 레거시 `resvg`/`usvg` 분리, **듀얼(`H`+`W`) 앱 아이콘** 교체에 이어, **Word → HWP/HWPX 직접 IR 역변환기**와 리본 상단 **1클릭 `HWP Editor` 모드 전환**까지 구현하고 `craft-i18n` 38개 언어 카탈로그가 포함된 릴리스 바이너리를 빌드했습니다 (로컬 `develop` @ `cde943a96`).

1. 전체 구조 분석, P0 버그 5건 수정 및 `resvg` 피처 분리 (`6a36a7dfb`)
2. HanWordCraft 듀얼(`H` + `W`) 앱 아이콘 제작 및 Windows 메타데이터 리브랜딩 (`22b418272`)
3. Word → HWP/HWPX 직접 IR 역변환기 구현 및 Save As / Export / CLI 연동 (`b4bcae912`)
4. 리본 탭 우측 1클릭 `HWP Editor` 전환 버튼 추가 및 `craft-i18n` 포함 릴리스 빌드 (`cde943a96`)

---

## 2. 작업 내용

### 2-1. 구조 분석 및 피처 분리 (`6a36a7dfb`)
- **L6(`crates/ui-egui`) 배치 유지**: `HwpSession`과 `HwpEditorState`를 `crates/engine`으로 내리지 않고 `ui-egui`에 유지해 업스트림 WordCraft와의 병합 충돌 면적을 최소화했습니다.
- **`hanwordcraft-hwp` 피처 분리**:
  - `native-session = ["rhwp/native-skia"]` (기본)
  - `svg-raster = ["native-session", "dep:resvg"]` (옵트인, 기본 비활성)
  - 루트 `Cargo.toml`에서 `default-features = false`로 선언하고 `crates/ui-egui`만 `native-session`을 활성화해, `wordcraft-cli` 의존성 트리에서 `skia-safe`를 제거하고 기본 릴리스 바이너리에서도 레거시 `resvg`/`usvg` 코드를 제외했습니다.

### 2-2. P0 버그 5건 수정 (`6a36a7dfb`)

| 번호 | 문제 | 수정 내용 |
| --- | --- | --- |
| **P0-1** | 이미 열린 HWP 문서를 다시 열거나(`alreadyOpen: true`) 경로 없는 `file.open`(`Ctrl+O`) 직후 디스크에서 `HwpSession`을 재로딩해 미저장 편집이 덮어써질 수 있음 | `maybe_attach_hwp_after_command`에 `alreadyOpen`·빈 `path` 가드 추가 |
| **P0-2** | 미저장 새 HWP 문서의 Save As / 닫기 저장 프롬프트(`AfterSave::Closing`) / `ui.fileBrowser(purpose="save")`가 별도 경로로 분리되어 누락됨 | `AfterPick::HwpSaveAs` 제거 후 `hwp_save_as_request()` + `AfterPick::SaveAs`로 통합, 비복사 저장에서 비-HWP 확장자 거부, 저장 시 `note_file_on_disk`·`break_undo_group()` 호출 |
| **P0-3** | Backstage Export(`copy: true`)가 일반 HWP 저장 경로로 흘러가 사본 내보내기가 정상 동작하지 않음 | `hwp_save_command`에서 `copy: true` 분기 추가 — `.pdf`는 네이티브 `export_pdf()`, `.hwp`/`.hwpx`는 `session.path`/`dirty` 비변경 복사, 기타 포맷은 `to_wordcraft_doc()` 메모리 내 직접 변환 후 저장 |
| **P0-4** | Standard Editor 전환 후 `.hwp`/`.hwpx` 경로에 일반 저장(`Ctrl+S`) 시 원본 덮어쓰기 보호 누락 | `legacy_word_path()`가 `!self.is_hwp_mode()`일 때 `.hwp`/`.hwpx`에 대해 `true`를 반환해 Save As로 유도 |
| **P0-5** | 다중 줄 문단 편집 시 `cached_or_query_cursor_rect`가 같은 문단이면 이전 커서 좌표를 재사용해 `local_edit_dirty_band`가 일부 줄을 놓침 | `cached_cur == cursor` 정확 일치 조건으로 수정, `break_undo_group()` 시 캐시 초기화, `dirty_band`를 `rect_before`·`rect_after`·문단 끝줄(`rect_end`) 합집합으로 계산 |

### 2-3. HanWordCraft 듀얼(`H` + `W`) 앱 아이콘 및 Windows 메타데이터 (`22b418272`)
- 한글(`.hwp`/`.hwpx`)과 워드(`.docx`)를 모두 지원하는 정체성을 살려, 접힌 문서 시트 위에 **스카이 블루 `H` 배지(`#0EA5E9`)**와 **딥 블루 `W` 배지(`#2563EB`)**를 함께 배치한 전용 아이콘(`hanwordcraft.svg`, `hanwordcraft-256.png`, `hanwordcraft.ico` 9종 해상도)을 제작하고 `ATTRIBUTION.md`에 등록했습니다.
- `apps/wordcraft/build.rs`의 Windows `VERSIONINFO`를 `HanWordCraft`로 맞추고 `build_channel.rs`·`main.rs`에 새 아이콘을 연결했습니다.

### 2-4. Word → HWP/HWPX 직접 IR 역변환기 (`b4bcae912`)
- `crates/hanwordcraft-hwp/src/export.rs`에 `write_hwp(&doc)` / `write_hwpx(&doc)`를 구현하고, `engine::io`(`SAVE_EXTS`, `io_ext::save`)·`Backstage Export`·`Save As`·`wordcraft-cli convert`까지 연동했습니다.
- **정밀 매핑**:
  - `wordcraft_doc::styles`의 `resolve_para_in` / `resolve_char_in`으로 `Title`(28pt)·`Subtitle`·`Heading1/2`·`Quote`·하이퍼링크·강조/음영 스타일을 해석해 `CharShape`/`ParaShape`로 중복 제거 intern
  - `TableStyleProps` + `PartSet::of_cell` + `part_borders`로 헤더 행 배경·흰 굵은 글씨, 줄무늬 행 음영, 첫 열 굵게, 스타일별 테두리·셀 여백·병합 셀(`col_span`/`row_span`)·중첩 표 반영
  - `Counters::next_label`로 글머리표(`•`)·번호 매기기(`1. 2. 3.`) 라벨 및 내어쓰기(`indent`/`hanging`) 반영
  - 인라인 이미지(`BinData` `attr=0x0101`/`Success` + `BinDataContent` + `Control::Picture`) 및 구역 머리글/바닥글(`Control::Header`/`Footer`) 지원
- **실사용 중 발견·수정한 왕복 버그 2건**:
  1. 머리글/바닥글 첨부 시 `para.text`에 `0x0010`을 중복 삽입해 첫 문단 앞 7글자가 잘리던 문제 → `rhwp` 계약(`para.controls.extend` + `align_ctrl_data_records()` + `char_count += 8`)에 맞춰 수정
  2. Word ↔ HWP 왕복마다 줄 간격이 1.2배 누적 증폭돼 페이지 수가 늘어나던 문제 → `Multiple`을 `m * 100.0`, `Exactly`/`AtLeast`를 `2 × HWPUNIT`으로 `style.rs`와 1:1 대칭화

### 2-5. 1클릭 `HWP Editor` 전환 버튼 및 `craft-i18n` 릴리스 빌드 (`cde943a96`)
- 리본 탭 줄 우측(`댓글 | 편집 | 공유` 왼쪽 옆)에 **`HWP Editor`**(`ui.switchToHwp`) 버튼을 추가했습니다. HWP 네이티브 툴바 우측의 `표준 편집기` 버튼과 대칭으로 동작하며, 디스크 저장 없이 메모리에서 즉시 HWPX로 변환해 네이티브 HWP 모드로 전환합니다 (기존 `.docx` 경로는 해제해 덮어쓰기 방지).
- `File › Save As`로 `.hwp`/`.hwpx` 저장 시에도 자동으로 네이티브 HWP 모드에 진입합니다 (`File › Export` 사본 저장은 기존 모드 유지).
- 로컬 릴리스 빌드 시 `CRAFT_I18N_DIR`·`CRAFT_I18N_REQUIRED=1`을 함께 지정해 한국어(`ko`) 포함 **38개 언어 카탈로그**가 임베딩된 바이너리를 생성했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `cargo tree` (`hanwordcraft-hwp`, `wordcraft-cli`, `wasm32`) | 통과 (`resvg`/`skia-safe`/`rhwp` 기대대로 분리 확인) |
| `cargo fmt --check` (`hanwordcraft-hwp`, `wordcraft-engine`, `wordcraft-ui-egui`, `wordcraft`) | 통과 |
| `cargo clippy --no-deps -p hanwordcraft-hwp` (`--no-default-features` / 기본 / `svg-raster`) | 통과 (경고 0) |
| `cargo test -p hanwordcraft-hwp` (기본 / `--no-default-features`) | 통과 (`21 passed, 1 ignored` / `6 passed`, 스타일·목록·헤더 첫 문단 무결성·3회 연속 왕복 줄 간격 무드리프트 검증 포함) |
| `wordcraft-ui-egui` 대상 테스트 | `hwp_editor` 신규 P0·전환 테스트, `save_types`(1/1), `file_dialogs`(58/58), `the_tab_strip_buttons_have_names`(1/1), `i18n::audit`(5/5) 통과 |
| `cargo xtask layers` (20 crates) · `xtask assets` (438 files) | 통과 |
| 릴리스 빌드 (`CRAFT_I18N_REQUIRED=1`, `WORDCRAFT_REQUIRE_WINRES=1`) | 성공 (`target/release/hanwordcraft.exe`, `276,158,464` bytes, `2026-12-31 09:15 KST`) |
| GUI 수동 확인 | `The Open Studio Handbook` Word ↔ HWP 1클릭 전환, 제목/표/목록/머리글 렌더링 및 한국어 UI 확인 완료 |

- 미실행 항목: `wasm32-unknown-unknown` 실제 컴파일(`rustup` 타깃 미설치로 의존성 트리만 확인), 기존 `hard_link` 원자 교체 단위 테스트(Windows 샌드박스 권한 제약).

---

## 4. 다음 할 일

- 로컬 `develop` 커밋 4건(`6a36a7dfb`, `22b418272`, `b4bcae912`, `cde943a96`) 원격 푸시 및 CI 확인
- P1 후속 과제 검토: `PageRasterWorker` 락 경합 완화, 바닥글 쪽번호 필드(`PAGE` → HWP `AutoNumber`) 변환 지원
