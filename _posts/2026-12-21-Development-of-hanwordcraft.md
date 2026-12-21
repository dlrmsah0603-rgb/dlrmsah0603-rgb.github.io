---
title: "hanwordcraft 개발기 (Rust 워드프로세서에 HWP/HWPX 네이티브 편집기 얹기)"
date: 2026-12-21 20:17:00 +0900
categories: [Projects, hanwordcraft]
tags: [Rust, WordCraft, HWP, HWPX, egui, rhwp, resvg, 개발기]
---

# hanwordcraft 개발기: 순수 Rust 워드프로세서에 HWP/HWPX 네이티브 편집기 얹기

**hanwordcraft**는 순수 Rust 워드프로세서 [WordCraft (`storytold/wordcraft`)](https://github.com/storytold/wordcraft)를 포크해, [rhwp (`edwardkim/rhwp`)](https://github.com/edwardkim/rhwp) 엔진을 통합한 **듀얼 모드(Dual-Mode) 문서 편집기**입니다.

- 저장소: [dlrmsah0603-rgb/hanwordcraft](https://github.com/dlrmsah0603-rgb/hanwordcraft)
- 연관 저장소: [dlrmsah0603-rgb/rhwp-for-hanwordcraft](https://github.com/dlrmsah0603-rgb/rhwp-for-hanwordcraft)

---

## 0. 개발 이유

대한민국의 많은 공공기관, 대학 등의 공식 문서에서 hwp를 택하여 문서를 작성하고, 배포합니다.

하지만 기존의 공식 한글 문서 리더기는 광고를 삽입해 문서를 읽어야 할 때, 특히 다수의 문서를 연속해서 열람하여야 할 때에 방해가 됩니다.

물론 이번 프로젝트에서도 사용된 오픈소스 rhwp가 존재합니다. 하지만 이미 현재 전세계적으로 널리 쓰이는 docx 문서를 열람하기 위해 word 프로그램을 사용하는데, 그와 비슷한 hwp 파일을 열람/편집/저장하기 위해 또 다른 프로그램을 깔아야 한다는 불편이 존재합니다.

그래서 wordcraft와 rhwp의 두 오픈소스를 합쳐서 한 프로그램 내에서 docx 문서와 hwp 문서를 모두 사용할 수 있는 hanwordcraft를 개발 시작하였습니다.

## 1. 왜 이런 구조로 만들었는가? (아키텍처 선택)

HWP/HWPX 문서를 WordCraft의 내부 문서 모델로 변환만 해서 편집하면 서식·표·레이아웃 손실이 생기기 쉽습니다. 반대로 WordCraft 본체 깊숙이 HWP 로직을 섞어 버리면 업스트림(`storytold/wordcraft`) 업데이트를 따라갈 때마다 대규모 머지 충돌이 발생합니다.

그래서 **듀얼 모드 + 격리된 어댑터 구조**를 택했습니다.

```text
hanwordcraft/
├── crates/
│   ├── hanwordcraft-hwp/   # [L2] rhwp IR → WordCraft 변환 + 네이티브 HwpSession
│   ├── engine/             # [L4] .hwp/.hwpx 확장자 분기 (not(wasm32) 조건부 의존)
│   └── ui-egui/
│       └── src/hwp_editor.rs  # [L6] HWP 네이티브 툴바/캔버스 (최소 진입점 훅만 연결)
└── rhwp_original/          # 원본 rhwp 소스 (workspace exclude, default-features = false)
```

- **일반 문서**(`.docx`, `.odt`, `.rtf`, `.md` 등): 기존 WordCraft 엔진과 UI 그대로 사용
- **한글 문서**(`.hwp`, `.hwpx`, 데스크톱 GUI): `rhwp::DocumentCore` + 순수 Rust(`resvg`) 래스터러 기반의 **HWP 네이티브 에디터**로 자동 전환 (필요 시 `Edit in WordCraft`로 변환 편집 가능)
- **WASM 격리**: `wasm32` 타깃에서는 `rhwp`/`resvg` 의존성을 조건부 컴파일로 제외하고 명시적 `Unsupported` 오류 반환
- **품질 원칙**: 워크스페이스 전체 `unsafe_code = "forbid"`, 크레이트 단위 `clippy::unwrap_used`·`expect_used`·`panic` 금지, `cargo xtask layers` 레이어 규칙 준수

---

## 2. 지금까지의 개발 기록 (Timeline)

### 2026-12-06 ~ 12-07 | 듀얼 모드 구현, 업스트림 병합, Sparse Checkout 최적화
- **`6fd39b7` (`feat: rhwp·resvg 기반 듀얼 모드 HWP/HWPX 네이티브 에디터 구현`)**
  - HWP 5.0 / HWP 3.0 / HWPX 자동 감지, `rhwp` SVG → `resvg` 순수 Rust 래스터화(`skia-safe` 미사용)
  - 본문·표 셀·글상자 클릭 커서 배치(`hit_test_native`), 한글 IME 조합(`Preedit`/`Commit`) 및 OS 후보창 위치 추적(`IMEOutput`), 글자/문단 서식, 스냅샷 기반 Undo/Redo(최대 60개), `.hwp`/`.hwpx` 저장 및 PDF 내보내기 구현
  - `convert.rs`에 `BinData` 이미지 크기 상한(32 MiB), 이미지 포맷 스니핑/allowlist, 중첩 그룹·표 깊이 제한 및 암호화/DRM 오류 매핑 적용
- **`a5e7b17` ~ `cbe7aaa`**: `rhwp` 업데이트 반영 및 `storytold/wordcraft` 업스트림 `main` 병합
- **`5123de7` (`docs: README에 rhwp_original 수동 클론 및 Sparse Checkout 안내 추가`)**
  - `rhwp` 저장소를 통째로 클론하면 샘플·바인딩·히스토리 때문에 **약 25 GB**에 달하는 문제를 해결하기 위해, 빌드에 꼭 필요한 6개 디렉터리(`src`, `crates`, `vendor`, `assets`, `ttfs`, `saved`)만 받는 `--filter=blob:none --depth=1 --sparse` 방식을 문서화해 **약 200 MB** 수준으로 경량화했습니다.

### 2026-12-15 | 1·2차 정적 코드 리뷰로 드러난 4가지 핵심 과제
`main`(`5123de7`) 기준으로 구조, 저장 경로, 오류 처리, 의존성, 렌더링 파이프라인을 정적 코드 리뷰한 결과, 유지할 만한 격리 설계와 함께 아래 4가지 우선 개선 과제가 도출되었습니다.

1. **[Medium] HWP 저장의 원자성 부족**: `write_hwp_to_path()`가 `std::fs::write()`로 기존 파일을 직접 덮어써 저장 도중 장애 시 문서 손상 위험
2. **[Medium] 선택 영역 삭제 오류 무시**: `delete_selection_if_any()`가 `delete_range_in_current_para()` 결과를 `let _ =`로 무시하고 selection을 지워, 삭제 실패 후 삽입 시 예기치 않은 편집 결과 발생
3. **[Medium] `rhwp_original` 재현성 미보장**: README에 `v0.9.2`(`c5208776...`)가 적혀 있지만 기본 클론 명령은 브랜치 HEAD를 받아 로컬 환경마다 빌드 기준이 달라질 수 있음
4. **[Low] 편집 후 동기 전체 래스터화 비용**: 문서 revision이 바뀔 때마다 텍스처 캐시 전체를 비우고 UI 스레드에서 `render_page_rgba()`를 동기 호출해 타이핑·삭제 시 입력 지연 유발

### 2026-12-18 ~ 12-19 | `develop` 브랜치 집중 개선 (`5dc8906`)
리뷰에서 지적된 4가지 과제를 `crates/engine`이나 `.github/workflows/` 같은 업스트림 영역을 건드리지 않고 해결했습니다.

1. **원자적 안전 저장 전환 (`crates/ui-egui/src/hwp_editor.rs`)**
   - WordCraft가 이미 보유한 `wordcraft_engine::io::write_file`(`safe_save`: 동일 폴더 임시 파일 기록 → 권한 유지 → `sync_all` → 원자적 `rename` 교체 → 실패 시 원본 유지 및 자동화 쓰기 루트 검사)를 `safe_write_path`로 연결해 HWP/HWPX 저장과 PDF 내보내기 모두 안전 저장 경로를 타도록 바꿨습니다.
2. **편집 오류 전파 및 `HwpSession` Undo 스냅샷 원자성 (`session.rs`, `hwp_editor.rs`)**
   - `delete_selection_if_any()`가 `Result<bool, String>`을 반환하도록 바꾸고 `Text`, `ImeEvent::Commit`, `Enter`, `Backspace`, `Delete`, `Tab`, `hwp_paste_command` 전체 호출부에서 실패 시 오류를 전파하고 선택 영역/커서를 보존하도록 수정했습니다.
   - `HwpSession` 내부에 `with_undo_snapshot()`을 도입해 7개 편집 메서드가 코어 호출에 **성공한 경우에만** `redo_stack`을 비우고 Undo 스냅샷·`dirty`·`revision`을 갱신하도록 보완했습니다. 실패 시 임시 스냅샷은 즉시 폐기합니다.
3. **`rhwp_original` 커밋 고정 및 빌드 검증 (`rhwp-original.rev`, `scripts/`, `build.rs`)**
   - 루트에 `rhwp-original.rev`(`c5208776a4d6c53eb228ad240a5253f79934eb19`)를 두고 단일 기준점으로 삼았습니다.
   - Windows(`scripts/setup-rhwp.ps1`)와 Unix(`scripts/setup-rhwp.sh`)용 설치·검증(`-Check`/`--check`)·동기화(`-Sync`/`--sync`, dirty 작업 트리 보호) 스크립트를 추가했습니다.
   - `crates/hanwordcraft-hwp/build.rs`가 빌드 시 `rhwp_original` `HEAD` 일치 여부를 확인해 불일치 시 경고를 출력하고, `HANWORDCRAFT_STRICT_RHWP_REV=1` 설정 시 빌드를 중단하도록 했습니다.
4. **SVG 해시 증분 캐시 + 백그라운드 래스터 워커 (`session.rs`, `hwp_editor.rs`)**
   - `HwpSession::render_page_svg()`와 `Send` 가능한 자유 함수 `rasterize_page_svg()`로 렌더링을 분리했습니다.
   - revision 변경 시 전체 캐시를 비우지 않고 페이지별 FNV-1a 64비트 SVG 해시가 같으면 기존 텍스처를 그대로 재사용합니다.
   - 변경된 페이지만 `PageRasterWorker` 백그라운드 스레드에서 coalescing(동일 페이지의 최신 작업으로 병합) 래스터화하고, 완료 전까지 이전 텍스처를 유지해 화면 깜빡임과 UI 스레드 지연을 줄였습니다.

### 2026-12-19 ~ 12-21 | 차등 리뷰 및 최신 `rhwp` 반영 (`d8fb11e`)
- `main`과 `develop` 간 교차 브랜치 심층 리뷰를 통해 `5dc8906`의 변경 사항과 함께 `PageRasterWorker::drop()`이 `JoinHandle`을 join하지 않고 detach하는 수명 특성(문서 종료 직후 진행 중인 1개 래스터 작업이 짧게 남을 수 있음)을 관찰 항목으로 기록했습니다.
- `d8fb11e`에서 `rhwp_original` 최신 업데이트를 반영했습니다.

---

## 3. 개발 결과 및 검증 현황

정적 리뷰 단계에서 보류되어 있던 로컬 빌드·테스트·린트 검증을 `develop`(`5dc8906`) 기준으로 수행했습니다.

### 통과한 검증 항목
| 검증 항목 | 결과 |
| --- | --- |
| `scripts/setup-rhwp.ps1 -Check` | 통과 (`rhwp-original.rev` 일치) |
| `cargo fmt --check -p hanwordcraft-hwp -p wordcraft-ui-egui` | 통과 |
| `HANWORDCRAFT_STRICT_RHWP_REV=1 cargo test -p hanwordcraft-hwp` | 통과 (10/10, Undo 오류 보존·SVG 분리 렌더링 테스트 포함) |
| `cargo clippy --no-deps -p hanwordcraft-hwp --all-targets -- -D warnings` | 통과 |
| `cargo test -p wordcraft-ui-egui --lib hwp_editor` (신규 저장/PDF·오류 전파·비동기 캐시·IME 포커스 테스트) | 통과 (`hard_link` 1건 제외 전 항목 통과) |
| `cargo test -p wordcraft-ui-egui --lib i18n::audit` | 통과 (5/5) |
| `cargo clippy --no-deps -p wordcraft-ui-egui --all-targets -- -D warnings -A clippy::nonminimal_bool` | 통과 |
| `cargo test -p wordcraft-engine --lib hwp_and_hwpx_extensions_dispatch_to_hwp_adapter` | 통과 (1/1) |
| `cargo xtask layers` | 통과 (20개 크레이트, 레이어 위반 없음) |
| `cargo xtask assets` | 통과 (412개 에셋 귀속 확인) |

### 환경 제약으로 미검증 / 추가 확인이 필요한 항목
- **`hard_link` 기반 원자적 교체 테스트**: Windows 샌드박스 환경의 `CreateHardLink` 권한 제한(`Access Denied`) 때문에 `hwp_save_replaces_existing_file_atomically_and_leaves_no_temp_files`는 일반 로컬 터미널/CI에서 확인이 필요합니다. (대신 `hard_link` 없이 덮어쓰기·재오픈·PDF 헤더·임시 파일 미잔류를 검증하는 `hwp_save_and_export_pdf_overwrite_cleanly_without_temp_files`는 통과 확인)
- **`wasm32-unknown-unknown` 의존성 트리 확인**: 오프라인 샌드박스 제약으로 `errno`/`js-sys` 다운로드가 불가해 보류되었습니다.
- **실측 및 수동 GUI 검증**: 대용량·다중 페이지 HWP/HWPX 문서에서의 타이핑 체감 지연 및 캐시 메모리 실측, 복잡 서식/표/글상자 round-trip fidelity는 추가 검증 대상입니다.

---

## 4. 앞으로의 로드맵

- [ ] `develop` 변경 사항의 `main` 병합 및 `HANWORDCRAFT_STRICT_RHWP_REV=1` 포함 CI 워크플로 실실행 검증
- [ ] 페이지 내부 **dirty-region 부분 SVG 재렌더링** (현재는 변경된 페이지 단위 비동기 재래스터화)
- [ ] **HWP 캔버스 우클릭 컨텍스트 메뉴** 구현 (복사·잘라내기·붙여넣기, 글자/문단 모양, 표 편집)
- [ ] **고급 편집 UI 확장**: 다중 문단 드래그 선택, 표 행/열 추가·삭제, 그림 삽입, 찾기/바꾸기

---

## 마치며

WordCraft 본체를 최대한 건드리지 않으면서 `hanwordcraft-hwp`와 `hwp_editor.rs`로 경계를 깔끔하게 나눈 덕분에, 이후 코드 리뷰에서 발견된 안전 저장·오류 전파·비동기 렌더링 개선까지 업스트림 충돌 없이 빠르게 반영할 수 있었습니다. 다음 단계에서는 실제 GUI 체감 성능 측정과 컨텍스트 메뉴·다중 문단 선택 같은 편집 UX 확장에 집중할 계획입니다.
