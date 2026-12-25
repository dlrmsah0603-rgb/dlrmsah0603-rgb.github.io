---
title: "[hanwordcraft] 2026-12-26 개발일지 (v1.0.0 릴리스·upstream 병합·native-skia 최적화·고급 편집 UI·그림 선택/리사이즈·HWP 새 문서 타일)"
date: 2026-12-26 02:20:00 +0900
categories: [Projects, hanwordcraft]
tags: [hanwordcraft, WordCraft, Rust, egui, HWP, HWPX, rhwp, 개발일지]
---

# [hanwordcraft] 2026-12-26 개발일지 (v1.0.0 릴리스·upstream 병합·native-skia 최적화·고급 편집 UI·그림 선택/리사이즈·HWP 새 문서 타일)

## 1. 오늘의 작업

업스트림 WordCraft(`upstream/main` @ `18b29644b`) 최신 커밋 병합과 HWP/HWPX 네이티브 편집 모드의 성능 최적화·편집 UI 확장을 모두 반영하고 **HanWordCraft v1.0.0** 릴리스 바이너리를 빌드·동기화했습니다 (`main` / `develop` @ `15c0e3983`).

1. 업스트림 WordCraft 최신 커밋 병합 (`69e3fc042`, `689108777`, `accea24a2`)
2. 렌더링·편집 성능 개선 (`28bf5df80`): `native-skia` 직접 래스터화, `patch_culling`, `set_partial`, 로컬/지연 편집 연동
3. 고급 편집 UI 확장·리브랜딩·전체화면 버그 수정 (`f55de6fd1`)
4. `File › New` / `Home` `HWP` 새 문서 타일 추가 및 네이티브 그림 선택·리사이즈·이동·삭제 (`7953d40d0`)
5. `File › New` / `Home` 첫 번째 칸에 `HWP` 타일 배치 (`15c0e3983`) 및 릴리스 빌드

---

## 2. 작업 내용

### 2-1. 업스트림 WordCraft 최신 커밋 병합 (`69e3fc042`, `689108777`, `accea24a2`)
- `storytold/wordcraft` `main` (`18b29644b`)까지의 최신 커밋을 `main`·`develop` 양쪽에 병합했습니다.
  - **PR #11951 (`2ae361dd8`)**: 목록 적용 시 빈 문단 건너뛰기 및 목록에서 벗어날 때 스타일·들여쓰기 정리
  - **PR #11573 (`18b29644b`)**: `craft-fonts c1db6d1` (인도계 8개 스크립트용 Noto Sans 추가) CI/릴리스 워크플로 핀 갱신

### 2-2. 렌더링·편집 성능 개선 (`28bf5df80`)
- 중간 SVG XML 직렬화·파싱을 우회해 `PageLayerTree` → `SkiaLayerRenderer`로 직접 래스터화(`native-skia`)하고, 워커 스레드별 캐시를 유지하도록 전환했습니다.
- `patch_culling`과 `dirty_band` 누적 + `TextureHandle::set_partial` 부분 업로드를 연결했습니다.
- 본문 짧은 삽입/삭제는 `replace_body_text_local_native`, 표 셀 편집은 지연 페이지네이션(`cellFlowChanged`·300ms 정지·저장/PDF/Undo/Redo/서식 변경 시 flush)을 사용하도록 적용했습니다.

**벤치마크 실측 (`--release`, `HANWORDCRAFT_HWP_PERF=1`)**

| 문서 / 위치 | 1x (이전 → 개선) | 2x (이전 → 개선) |
| --- | --- | --- |
| `blank2010` | 6.26ms → **0.19ms** | 6.94ms → **0.25ms** |
| `pr360-edward` | 36.87ms → **0.89ms** | 56.25ms → **1.27ms** |
| `s-hwpx-02` | 224.66ms → **2.86ms** | 186.20ms → **3.12ms** |
| `111exam_social` 본문 | 844.21ms → **10.32ms** | 906.60ms → **10.69ms** |
| `111exam_social` 표 셀 | 845.76ms → **11.20ms** | 963.88ms → **11.12ms** |

### 2-3. 고급 편집 UI 확장·리브랜딩·버그 수정 (`f55de6fd1`)
- **표 행/열 편집**: 중첩 표 포함 행/열 추가·삭제, 마지막 행/열 삭제 방지, 툴바·우클릭 메뉴·`table.*` 명령 연동.
- **그림 삽입**: PNG/JPEG/GIF/BMP 헤더 크기 파싱, 가용 폭 자동 맞춤 축소, 본문/표 셀 문단 고정 분기, `insert.picture` 라우팅.
- **찾기/바꾸기**: `Ctrl+F`/`Ctrl+H` 기존 다이얼로그 재사용, 본문 + 1단 표 셀 검색 및 단일/전체 치환, 대소문자 구분 지원(미지원 옵션·Highlight All 거부 안내).
- **다중 문단 / 동일 셀 선택**: 다중 페이지 드래그, `Shift+방향키`, `Ctrl+A`, 선택 하이라이트, 복사/잘라내기/삭제/덮어쓰기 및 글자 서식 일괄 적용.
- **리브랜딩 & 버그 수정**: OS 창 제목·About 화면·Backstage 문구를 `HanWordCraft`로 정리하고, `F`/`Shift+F` 입력 시 전체화면으로 들어가던 기본 단축키를 제거(`F11`만 유지)했습니다.

### 2-4. 그림 선택·리사이즈·이동·삭제 및 HWP 새 문서 타일 (`7953d40d0`, `15c0e3983`)
- `crates/hanwordcraft-hwp`에 `HwpPictureTarget`, `HwpPictureHit`과 `build_page_render_tree` 기반 `hit_test_picture`(역순 탐색 최상단 우선)·`picture_bounds`·`set_picture_geometry`·`delete_picture`를 구현했습니다 (본문·표 셀/글상자 지원, Undo/Redo 단일 스냅샷).
- `crates/ui-egui/src/hwp_editor.rs`에 선택 테두리·8방향 리사이즈 핸들(모서리 비율 유지 / `Shift` 해제, 최소 16px), 부동 그림 드래그 이동(`75 HU/px`), `Delete`/`Backspace` 삭제, `Escape` 선택 해제, 우클릭 메뉴·툴바 `Delete Picture` 버튼을 추가했습니다.
- `Escape` 키가 `egui::Memory::begin_pass`에서 포커스를 해제해 캔버스까지 전달되지 않던 문제를 `HWP_CANVAS_FOCUS_FILTER`(`tab`/`horizontal_arrows`/`vertical_arrows`/`escape`)와 `request_focus_with_filter`/`set_focus_lock_filter`로 해결했고, `window_cancel` 폴백(`clear_picture_selection_on_cancel`)도 함께 유지했습니다.
- `File › New` 및 `File › Home` 화면 첫 번째 칸에 `HWP` 타일을 배치해 클릭 즉시 빈 네이티브 HWP 문서(`HwpSession::new_blank(HwpFormat::Hwp)`)를 만들 수 있도록 했습니다 (`Blank document`는 두 번째 칸).

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `cargo fmt -p hanwordcraft-hwp -p wordcraft-ui-egui --check` | 통과 |
| `cargo clippy --no-deps -p hanwordcraft-hwp --all-targets -- -D warnings` | 통과 (경고 0) |
| `cargo clippy --no-deps -p wordcraft-ui-egui --all-targets -- -D warnings -A clippy::nonminimal_bool` | 통과 (경고 0) |
| `cargo test -p hanwordcraft-hwp` | 통과 (`21 passed, 0 failed, 1 ignored`, `picture_hit_test_resize_delete_and_undo` 포함) |
| `wordcraft-ui-egui` `hwp_editor::tests` + `backstage::tests` | 통과 (`59 passed, 0 failed`, `hard_link` 원자 교체 테스트는 샌드박스 권한 제약으로 제외) |
| `15c0e3983` 타일 순서 변경 후 `backstage::tests` | 통과 (`45 passed, 0 failed`) |
| 릴리스 빌드 (`target/release/hanwordcraft.exe`) | 성공 (`266,632,704` bytes, `2026-12-26 오전 2:16:00`) |

---

## 4. 다음 할 일 / 알려진 제한 사항

- WebAssembly(`wasm32`) 빌드에는 HWP/HWPX 네이티브 로더/에디터가 포함되지 않습니다.
- 찾기/바꾸기는 대소문자 구분만 지원하며(정규식·와일드카드·전체 강조 미지원), 검색 범위는 본문과 1단 표 셀입니다.
- GitHub Actions의 `rhwp_original` checkout(`.gitmodules`) 차단 해소가 남아 있습니다.
