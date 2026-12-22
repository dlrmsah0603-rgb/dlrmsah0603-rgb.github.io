---
title: "[hanwordcraft] 2026-12-22 개발일지 (코드 레벨 잔존 위협 해결)"
date: 2026-12-22 14:11:00 +0900
categories: [Projects, hanwordcraft]
tags: [hanwordcraft, Rust, WordCraft, HWP, HWPX, egui, rhwp, 개발일지]
---

# [hanwordcraft] 2026-12-22 개발일지 (코드 레벨 잔존 위협 해결)

## 1. 오늘의 목표

이전 `develop` 개선(`5dc8906`)에서 HWP 안전 저장, 선택 영역 삭제 오류 전파, `rhwp` 커밋 고정, 비동기 SVG 해시 페이지 캐시를 반영했지만, 이후 `rhwp` 업데이트(`d8fb11e`, `e5ffec4`)와 `2026-12-22` 차등 리뷰를 거치며 **코드·설정 레벨 잔존 위협 2가지**가 남아 있었습니다.

1. **`rhwp` 고정 SHA 불일치**: `rhwp_original`이 `v0.9.3`(`d29161a1...`)으로 올라갔지만 `rhwp-original.rev`와 `README.md`는 이전 `v0.9.2`(`c5208776...`)를 가리키고 있어 `setup-rhwp.ps1 -Check` 및 `HANWORDCRAFT_STRICT_RHWP_REV=1` 빌드가 실패하는 상태
2. **백그라운드 래스터 워커 종료 시 detach 위험**: `PageRasterWorker::drop()`이 `shutdown` 플래그만 세우고 `JoinHandle`을 `join()`하지 않아, 문서를 닫거나 전환한 직후 실행 중이던 래스터 스레드가 분리(detach)된 채 남을 수 있는 수명 관리 문제

오늘은 이 두 가지 코드·설정 레벨 위험을 정리하고 회귀 테스트와 로컬 검증까지 마무리했습니다.

---

## 2. 작업 내용

### 2-1. `rhwp_original` 핀 및 문서 동기화
- **`rhwp-original.rev`**: `c5208776a4d6c53eb228ad240a5253f79934eb19` → `d29161a12171a8dab4982089752b25414fd2bd4f`
- **`README.md`**: 기준 버전 표기를 `v0.9.3`(`d29161a12171a8dab4982089752b25414fd2bd4f`)로 갱신

이제 `rhwp-original.rev`와 실제 `rhwp_original` HEAD가 일치하므로, `scripts/setup-rhwp.ps1 -Check` 및 `HANWORDCRAFT_STRICT_RHWP_REV=1` 기반 엄격 빌드가 경고 없이 통과합니다.

### 2-2. `PageRasterWorker::drop()` 스레드 종료 수명 정리 (`crates/ui-egui/src/hwp_editor.rs`)
기존 `Drop` 구현은 `self.handle.take()`로 핸들을 버리기만 해서 스레드가 끝날 때까지 기다리지 않았습니다.

```rust
impl Drop for PageRasterWorker {
    fn drop(&mut self) {
        let (lock, cvar) = &*self.shared;
        {
            let mut queue = lock.lock().unwrap_or_else(PoisonError::into_inner);
            queue.shutdown = true;
            queue.pending.clear();
            cvar.notify_all();
        }
        if let Some(handle) = self.handle.take() {
            let _ = handle.join();
        }
    }
}
```

- `lock`을 먼저 해제한 뒤 `handle.join()`을 호출하고, 워커 루프는 깨어난 직후와 결과 반영/`ctx.request_repaint()` 직전 모두 `queue.shutdown`을 확인하므로 데드락 없이 안전하게 종료됩니다.
- 동일 페이지의 중복 작업을 최신 revision으로 덮어쓰는 로직도 `RasterQueue::enqueue()` 메서드로 분리해 단위 테스트 가능하게 정리했습니다.

### 2-3. 워커 종료·취소·병합 회귀 테스트 추가
`crates/ui-egui/src/hwp_editor.rs`에 `page_raster_worker_drop_cancels_pending_and_joins_thread` 테스트를 추가했습니다.
- 같은 페이지에 대해 revision 1 → 2를 연속 `enqueue`했을 때 대기 큐에 최신 1건만 남는지(coalescing) 확인
- 워커를 띄우고 작업을 넣은 직후 `drop(worker)` 호출 시:
  - `Arc::strong_count(&shared) == 1`로 워커 스레드가 완전히 종료되어 `join()`되었는지 확인
  - `queue.shutdown == true` 및 `queue.pending.is_empty()` 확인

---

## 3. 로컬 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `scripts/setup-rhwp.ps1 -Check` | 통과 (`d29161a12171a8dab4982089752b25414fd2bd4f` 일치) |
| `HANWORDCRAFT_STRICT_RHWP_REV=1 cargo test --offline -p hanwordcraft-hwp` | 통과 (10/10, `rhwp v0.9.3`, 불일치 경고 없음) |
| `cargo fmt --check -p hanwordcraft-hwp -p wordcraft-ui-egui` | 통과 |
| `cargo test --offline -p wordcraft-ui-egui --lib hwp_editor::tests::page_raster_worker_drop_cancels_pending_and_joins_thread` | 통과 (1/1) |
| `cargo test --offline -p wordcraft-ui-egui --lib hwp_editor::tests::hwp_page_cache_reuses_unchanged_svg_and_rasterizes_async` | 통과 (1/1) |
| `cargo clippy --offline --no-deps -p hanwordcraft-hwp --all-targets -- -D warnings` | 통과 |
| `cargo clippy --offline --no-deps -p wordcraft-ui-egui --all-targets -- -D warnings -A clippy::nonminimal_bool` | 통과 |

*(참고: Windows 샌드박스 제약으로 보류된 `hard_link` 기반 원자적 교체 테스트와 오프라인 `wasm32` 의존성 트리 확인은 일반 로컬 터미널/CI에서 별도 검증 예정)*

---

## 4. 남은 과제 (운영·검증·기능 확장)

코드 레벨에서 지적되었던 잔존 위협은 오늘 작업으로 모두 정리되었습니다. 이제 남은 항목은 운영·실측·기능 확장 영역입니다.

- [ ] 현재 변경 사항 커밋 및 `develop` → `main` 병합
- [ ] GitHub 브랜치 보호 설정 및 `HANWORDCRAFT_STRICT_RHWP_REV=1` 포함 CI 실행 확인
- [ ] 실제 Windows GUI에서 HWP/HWPX 편집·저장·PDF 내보내기 E2E 및 대용량 문서 체감 성능 실측
- [ ] 기능 확장: 페이지 내부 dirty-region 부분 재렌더링, 우클릭 컨텍스트 메뉴, 다중 문단 드래그 선택, 표 행/열 편집, 그림 삽입, 찾기/바꾸기
