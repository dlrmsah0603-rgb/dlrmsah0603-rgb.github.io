---
title: "[PersonalServer] 2026-12-25 개발일지 (취소 기능·실시간 진행률·yt-dlp-ejs 실기기 수정)"
date: 2026-12-25 20:15:00 +0900
categories: [Projects, PersonalServer]
tags: [PersonalServer, Homedroid, AlpineLinux, Python, yt-dlp, Discord, ffmpeg, 개발일지]
---

# [PersonalServer] 2026-12-25 개발일지 (취소 기능·실시간 진행률·yt-dlp-ejs 실기기 수정)

## 1. 오늘의 목표

갤럭시 Z 폴드3(Homedroid 2.0.1, Alpine Linux v3.25)에서 Discord 봇과 YouTube 아카이빙을 실제 구동하면서 확인한 문제들을 해결했습니다.

1. 다운로드 중·대기·라이브·예정 스트림 취소 및 대기열 조회 기능(`/queue`, `/cancel`) 추가
2. `/status`·`/queue`에 실시간 진행 상태(일반 영상 퍼센트, 라이브 진행 시간) 표시
3. 실기기 테스트에서 드러난 멤버십 포맷 오류(`yt-dlp-ejs` 누락), PRoot 취소 미종료, 대기열 미인계, 예정 방송(`is_upcoming`) 오큐잉 수정

---

## 2. 작업 내용

### 2-1. 다운로드·대기·라이브 취소 및 대기열 조회 (`c8db695`)
- `home_archive/database.py`: `mark_cancelled()`, `cancel_queued()`, `list_queue()`를 추가하고, `cancelled` 상태는 `requeue_failed()`로 되살아나지 않도록 분리했습니다(재다운로드는 `/download`로 가능).
- `home_archive/archiver.py`: `_exec()`를 `subprocess.Popen` 기반으로 전환하고, `DownloadCancelledError`, `parse_cancel_target()`(URL / 11자리 ID / `all`), `cancel()`, `cancel_all()`을 구현해 취소 시 `WORK_DIR` 임시 파일 정리 및 보관 폴더 이동 차단을 보장했습니다.
- `home_archive/live.py`: 진행 중인 라이브 녹화 및 예정 스트림(`is_upcoming`) 취소와 이후 `/streams` 스캔에서의 재감지 방지를 추가했습니다.
- `home_archive/bot.py`: `/queue`, `/cancel <target>` 슬래시 명령어를 추가했습니다.

### 2-2. PRoot 실기기 취소 미종료 및 대기열 미인계 수정 (`8bfd671`, `86a40bb`, `3315301`)
- **자식 `ffmpeg` 잔존 / PRoot 종료 실패**: `OvyHOzTbpDw` 취소 시 자식 `ffmpeg`만 살아남거나, `9ubnw6FWtcs` 취소 시 `os.killpg()`만으로는 `yt-dlp` 본체(PID `8456`)가 종료되지 않는 문제를 실기기 `ps`로 확인했습니다.
  - `start_new_session=True` 적용 후 **`psutil.Process.children(recursive=True)` + `os.killpg()` + 직접 `proc.terminate()/kill()`** 3중 종료로 보강하고, `SIGTERM` → `SIGKILL` 유예를 `5초 → 2초`로 단축하며 취소 로그를 추가했습니다.
- **대기열 미인계**: 앞 작업(`limit=1`) 실행 중 `/download`로 들어온 항목이 다음 30분 주기까지 `[queued]`에 멈추는 문제를 `_rerun_requested` 플래그로 수정했습니다.

### 2-3. 실시간 진행률(일반 영상 퍼센트 · 라이브 시간) 추가 (`3ab56ea`)
- `yt-dlp --newline` 출력(`[download] 45.2% ...`)과 `ffmpeg` stderr의 `time=HH:MM:SS` 출력을 실시간 파싱해 `/status`와 `/queue`에 표시하도록 연동했습니다.
- 후처리 단계는 `mp4 remux 중...`, `보관 폴더 이동 중...`으로 표시됩니다.

### 2-4. 멤버십 영상(`9ubnw6FWtcs`) 포맷 오류 해결 및 예정 방송 제외 (`f5e7abb`, `faf1a0c`)
- `Requested format is not available` 오류에서도 쿠키 재시도를 허용하고 `--format`을 `bv*+ba/b`로 완화했습니다.
- 실기기 `-v` 로그에서 Homedroid 배포 venv(`/srv/home-archive/.venv`)에 **`yt-dlp-ejs`**가 설치되지 않아 `deno`가 JS 챌린지를 풀지 못하고 `Only images are available`를 반환하던 근본 원인을 확인해 `pyproject.toml`에 `"yt-dlp-ejs>=0.8"`을 추가했습니다.
- 278일 뒤 예정된 대기방(`【FREE CHAT】HiRyS!`, `YgRGMmcfHO8`)이 VOD 큐에 들어가 실패 처리되는 문제를 막기 위해 `is_upcoming` 스캔 제외 및 `"this live event will begin in"` → `skipped` 처리를 추가했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| `python -m py_compile` 전체 모듈 | 통과 (오류 0) |
| `python -W default -m unittest discover -s tests -v` | 통과 (`62/62`, 경고 0) |
| 실기기(SM-F926N, Android 15, Homedroid 2.0.1) 상태 | 배터리 79% / 27.9°C, RAM 5.9GB 여유, 업타임 5d 4h |
| 멤버십 영상 `9ubnw6FWtcs` 재배포 후 다운로드 | `yt-dlp-ejs` 자동 설치 및 실시간 퍼센트(`2.6% → 5.7%`, `14.62MiB/s`) 출력 확인 |
| `develop` / `master` 머지 및 노션 동기화 | 완료 (`3315301`) |
