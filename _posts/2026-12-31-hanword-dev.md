---
title: "[hanwordcraft] 2026-12-31 개발일지 (han-v1.2.0 · P0 버그 5건·Word→HWP 직접 변환·1클릭 전환·upstream/main 병합)"
date: 2026-12-31 15:10:00 +0900
categories: [Projects, hanwordcraft]
tags: [hanwordcraft, WordCraft, Rust, egui, HWP, HWPX, rhwp, 개발일지]
---

# [hanwordcraft] 2026-12-31 개발일지 (han-v1.2.0 · P0 버그 5건·Word→HWP 직접 변환·1클릭 전환·upstream/main 병합)

## 1. 오늘의 작업

`hanwordcraft` 전체 아키텍처 점검과 **P0 버그 5건** 수정, 레거시 `resvg`/`usvg` 분리, **듀얼(`H`+`W`) 앱 아이콘** 교체, **Word → HWP/HWPX 직접 IR 역변환기** 및 리본 **1클릭 `HWP Editor` 전환** 구현, `upstream/main`(`402187ea2`) 병합과 `craft-i18n` 핀 갱신까지 모두 마치고 **`han-v1.2.0`** (`main` / `develop` @ `6538182ef`)을 동기화했습니다.

1. 전체 구조 분석, P0 버그 5건 수정 및 `resvg` 피처 분리 (`6a36a7dfb`)
2. HanWordCraft 듀얼(`H` + `W`) 앱 아이콘 제작 및 Windows 메타데이터 리브랜딩 (`22b418272`)
3. Word → HWP/HWPX 직접 IR 역변환기 구현 및 Save As / Export / CLI 연동 (`b4bcae912`)
4. 리본 탭 우측 1클릭 `HWP Editor` 전환 버튼 추가 (`cde943a96`)
5. `upstream/main`(`402187ea2`) 병합 충돌 3건 해결, `craft-i18n` 핀(`78b1108e`) 갱신 및 릴리스 빌드 (`6538182ef`, `han-v1.2.0`)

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

### 2-5. 1클릭 `HWP Editor` 전환 버튼 (`cde943a96`)
- 리본 탭 줄 우측(`댓글 | 편집 | 공유` 왼쪽 옆)에 **`HWP Editor`**(`ui.switchToHwp`) 버튼을 추가했습니다. HWP 네이티브 툴바 우측의 `표준 편집기` 버튼과 대칭으로 동작하며, 디스크 저장 없이 메모리에서 즉시 HWPX로 변환해 네이티브 HWP 모드로 전환합니다 (기존 `.docx` 경로는 해제해 덮어쓰기 방지).
- `File › Save As`로 `.hwp`/`.hwpx` 저장 시에도 자동으로 네이티브 HWP 모드에 진입합니다 (`File › Export` 사본 저장은 기존 모드 유지).

### 2-6. `upstream/main` 병합 충돌 해결 및 `craft-i18n` 핀 갱신 (`6538182ef`, `han-v1.2.0`)
- **`upstream/main`(`402187ea2`) 병합 충돌 3건 해결**:
  - `.github/workflows/printing.yml`: 업스트림 `windows`/`macos` 잡 분리·`CRAFT_CACHE_UNITS`·`file_access::tests`를 유지하고, 양쪽 잡 `setup-command` 및 `lint-command`에 `sh scripts/setup-rhwp.sh`를 유지·추가
  - `crates/ui-egui/src/backstage/new_page.rs`: `built_in_templates(ui, &cards, &source, false)` 호출을 유지하면서 `id == "hwp"` → `app.new_hwp_document()` 분기 보존
  - `Cargo.lock`: `wordcraft-validate`에서 `rhwp`의 `cfb 0.17.0`과 구분되도록 `"cfb 0.15.0"`을 유지하고 `"chrono"` 추가 반영
- **`..\craft-i18n` 핀 갱신**: `02f59568` → **`78b1108ea135f9f2d265067af068628deefe76e1`** (`craft-i18n.rev` 일치). `locales/ko/wordcraft.tsv` 충돌 정리 시 기존 `# HanWordCraft HWP native mode` 한국어 번역 및 신규 키(`HWP Editor`, `Hangul document (*.hwp/.hwpx)`, `Switched to HWP editor`) 보존.
- **앞으로의 병합 전략**: 평소에는 정식 태그(`v0.x.y`) 기준으로 동기화하고, 급한 수정이 필요할 때만 예외적으로 `upstream/main`을 당겨오는 방향으로 정리했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `git diff --check` (충돌 파일 3개) · `cargo metadata --format-version 1 --locked` | 통과 |
| `cargo check --locked -p wordcraft -p hanwordcraft-hwp -p wordcraft-validate` | 통과 |
| `cargo fmt -p hanwordcraft-hwp -p wordcraft-ui-egui --check` | 통과 |
| `cargo clippy --no-deps -p hanwordcraft-hwp` (`--no-default-features` / 기본 / `svg-raster`) | 통과 (경고 0) |
| `cargo test -p hanwordcraft-hwp` (기본 / `--no-default-features`) | 통과 (`21 passed, 1 ignored` / `6 passed`) |
| `wordcraft-ui-egui` 대상 테스트 | `backstage::tests` + `hwp_editor` 전환 2건(`50/50`), `save_types`(1/1), `file_dialogs`(58/58), `the_tab_strip_buttons_have_names`(1/1), `i18n::audit`(5/5) 통과 |
| `cargo xtask layers` (20 crates) · `xtask assets` (447 files) | 통과 |
| 릴리스 빌드 (`CRAFT_I18N_REQUIRED=1`, `WORDCRAFT_REQUIRE_WINRES=1`) | 성공 (`target/release/hanwordcraft.exe`, `280,440,320` bytes, `2026-12-31 14:09 KST`, **47개 로캘** 임베딩) |
| GUI 수동 확인 | `The Open Studio Handbook` Word ↔ HWP 1클릭 전환, 제목/표/목록/머리글 렌더링 및 한국어 UI 확인 완료 |

---

## 4. 다음 할 일

- 다음 업스트림 동기화부터 정식 태그(`v0.23.0` 등) 기준으로 병합
- P1 후속 과제 검토: `PageRasterWorker` 락 경합 완화, 바닥글 쪽번호 필드(`PAGE` → HWP `AutoNumber`) 변환 지원
