---
title: "[hanwordcraft] 2026-12-25 개발일지 (upstream v0.22.0 병합 후 검증·렌더링 구간별 ms 계측·우클릭 컨텍스트 메뉴)"
date: 2026-12-25 04:35:00 +0900
categories: [Projects, hanwordcraft]
tags: [hanwordcraft, WordCraft, Rust, egui, HWP, HWPX, rhwp, 개발일지]
---

# [hanwordcraft] 2026-12-25 개발일지 (upstream v0.22.0 병합 후 검증·렌더링 구간별 ms 계측·우클릭 컨텍스트 메뉴)

## 1. 오늘의 작업

`upstream/main` (`v0.22.0`, `a6435c2a8`) 병합 이후 아래 3가지 작업을 마무리하고 로컬 커밋(`ca15c7df8`)과 Notion 기록을 갱신했습니다.

1. `Cargo.lock` 버전 동기화 확인 및 병합 후 검증·릴리스 재빌드
2. 렌더링 파이프라인 구간별 ms 계측(`[hwp-perf]`) 추가
3. HWP 캔버스 기본 우클릭 컨텍스트 메뉴 및 `edit.cut`·시스템 클립보드 연동

---

## 2. 작업 내용

### 2-1. `Cargo.lock` 동기화 (`ca15c7df8`)
- `Cargo.lock`의 `hanwordcraft-hwp` 버전을 워크스페이스(`0.22.0`)에 맞춰 `0.21.0` → `0.22.0`으로 1줄 동기화했습니다.

### 2-2. 렌더링 구간별 ms 계측 추가 (`[hwp-perf]`)
- `crates/hanwordcraft-hwp/src/{lib,session,tests}.rs`에 `RasterTimings`, `rasterize_page_svg_timed`, `hwp_perf_enabled`, `log_hwp_perf`를 추가하고, 편집 7종과 `undo`/`redo`에 `op` 단위 시간 로깅을 붙였습니다.
- `crates/ui-egui/src/hwp_editor.rs`에서 SVG 생성/해시/재사용, `usvg` 파싱, `resvg` 래스터화, GPU 업로드 시간을 `[hwp-perf]` 로그로 기록하도록 연결했습니다.
- `HANWORDCRAFT_HWP_PERF=1` 환경변수 또는 `debug` 로그 레벨에서만 출력됩니다.

### 2-3. HWP 우클릭 컨텍스트 메뉴 및 클립보드 연동
- `crates/ui-egui/src/hwp_editor.rs`에 기본 우클릭 컨텍스트 메뉴(`Undo`, `Redo`, `Cut`, `Copy`, `Paste`, 글자 서식 4종, 정렬 4종)를 추가하고, 메뉴가 열린 동안 캔버스 키 입력을 비활성화했습니다.
- `edit.cut`을 구현하고 `edit.copy`/`edit.cut`을 시스템 클립보드(`crate::system_clipboard::put_result`)와 연동했습니다.
- `crates/ui-egui/src/app/commands.rs`의 `execute_command` 복잡도 경고(30) 해소를 위해 오류 상태 표시를 `hwp_intercept_command` 안으로 옮기고 `maybe_attach_hwp_after_command`로 분리했으며, `TODO.md` 완료 항목을 정리했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `scripts/setup-rhwp.ps1 -Check` (`d29161a1...`) | 통과 |
| `cargo fmt --check` (`hanwordcraft-hwp`, `wordcraft-ui-egui`) | 통과 |
| `cargo clippy` (`hanwordcraft-hwp`, `wordcraft-ui-egui`) | 통과 |
| `hanwordcraft-hwp` 단위 테스트 (`HANWORDCRAFT_STRICT_RHWP_REV=1`) | 통과 (`11/11`, `hard_link` 원자 교체 테스트는 Windows 샌드박스 `Access Denied`로 미실행·유지) |
| `wordcraft-ui-egui` `hwp_editor` 테스트 | 통과 (`10/10`, 최종 리팩터링 후 `hwp_cut_and_copy...`·`hwp_canvas_keeps_focus...` 2건 재검증) |
| `i18n::audit` / `wordcraft-engine` HWP·HWPX 디스패치 | 통과 (`5/5`, `1/1`) |
| `cargo xtask layers` / `cargo xtask assets` | 통과 (`20 crates` 위반 없음, `435` 파일 귀속 확인) |
| `wasm32-unknown-unknown` 의존성 트리 (`cargo tree --depth 1`) | 통과 (`rhwp`/`resvg`/`usvg` 미포함) |
| 릴리스 빌드 (`target/release/hanwordcraft.exe`) | 성공 (`256,192,000` bytes) |
| GUI 수동 E2E 및 `HANWORDCRAFT_HWP_PERF=1` 실측 | 미실행 |

---

## 4. 남은 과제

- [ ] `develop` 브랜치 커밋(`ca15c7df8`) 원격 `push`
- [ ] GitHub Actions의 `rhwp_original` checkout(`.gitmodules`) 차단 해소
- [ ] `HANWORDCRAFT_HWP_PERF=1` 실측 결과를 바탕으로 dirty-region / 직접 래스터화 방향 결정
- [ ] 표 행/열 편집, 다중 문단 드래그 선택 등 고급 편집 UI 확장
- [ ] 리팩터링 이후 나머지 `hwp_editor` 테스트 8건 재실행 및 실제 GUI 수동 E2E 확인
