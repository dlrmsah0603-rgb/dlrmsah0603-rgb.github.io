---
title: Flutter 생산성 앱 개발기
date: 2026-12-21 18:10:00 +0900
categories: [Projects, Bygo]
tags: [app, flutter]
---

# [Project BYGO] 외출 체크리스트·캘린더·할 일을 하나로 — Flutter 오프라인 퍼스트 생산성 앱 개발기

> **Repository**: [dlrmsah0603-rgb/ProjectBygo](https://github.com/dlrmsah0603-rgb/ProjectBygo)  
> **개발 기간**: 2026.09.22 ~ 2026.12.19 (진행 중)  
> **기술 스택**: Flutter, Dart (`^3.13.5`), Material 3, `table_calendar`, `shared_preferences`, `flutter_local_notifications`, `google_sign_in`, `googleapis` (Calendar v3 · Tasks v1 · Drive v3)

---

## 1. 프로젝트 소개 및 기획 배경

외출할 때마다 "지갑 챙겼나? 사원증은? 운동복은?"을 확인하는 소지품 체크리스트, 매일 반복되는 일정 관리(캘린더), 마감 기한이 있는 할 일(To-Do)은 일상에서 늘 맞물려 돌아가지만 대부분 별도의 앱으로 흩어져 있습니다.

**Project BYGO**는 이 세 가지를 하나의 흐름으로 통합한 **오프라인 퍼스트(Offline-First) Flutter 생산성 앱**입니다.

- 일정에 **외출 상황(예: 출근, 운동)**과 **사전 준비시간(10분 전 ~ 2시간 전)**을 연결해 두면,
- 준비시간이 도래했을 때 **네이티브 푸시 알림**을 보내고 미완료 체크리스트로 자동 포커싱하며,
- 체크리스트를 100% 완료하면 **캘린더에 외출 완료 기록을 자동 등록**하고,
- 일정 정각 또는 사용자가 지정한 **하루 시작 시간(예: 00:00)**이 되면 체크리스트와 반복 할 일을 자동으로 다음 주기로 초기화합니다.
- 여기에 **Google Calendar · Tasks 양방향 동기화**와 **Google Drive 앱데이터 자동 백업**을 더해 기기 간 연속성까지 확보했습니다.

---

## 2. 현재까지의 개발 결과 (핵심 기능 & 아키텍처)

### 2.1. 아키텍처: `Lifting State Up` & 3계층 구조

외부 상태 관리 프레임워크에 의존하기보다 Flutter 기본 원리인 **상태 끌어올리기(Lifting State Up)**와 **단방향 데이터 흐름(`Data Down, Actions Up`)**을 중심으로 구조를 단순하고 명확하게 유지했습니다.

```text
[ main.dart (Root State: _schedules, _todos, _situations, 설정/동기화 오케스트레이션) ]
        │                                                    ▲
        │ 1. Data Down (생성자 매개변수 전달)                 │ 2. Actions Up (콜백 호출)
        ▼                                                    │
[ 4탭 PageView: CalendarScreen ↔ TodoScreen ↔ SituationScreen ↔ SettingsScreen ]
        │
        ▼
[ models/ (Schedule, TodoItem, Situation)  |  services/ (Storage, GoogleSync, Notification) ]
```

- **`lib/main.dart`**: 단일 진실 공급원(Single Source of Truth)이자 2초 주기 라이프사이클 엔진(`_lifecycleTimer`), 백그라운드 동기화(5초 쓰로틀링 / 2초 디바운스), 알림 딥링크 라우팅을 총괄합니다.
- **`lib/models/`**: 반복 일정 $O(1)$ 판별(`occursOn`), 말일 보정(`repeatMonthEnd`), 할 일 자동 재활성화, Google 동기화 메타데이터(`googleEventId`, `googleTaskId`, `lastEditedTime`, `isDeleted`)를 캡슐화합니다.
- **`lib/services/`**: 로컬 저장·백업(`StorageService`), Google API 양방향 동기화(`GoogleSyncService`), OS 네이티브 알림(`NotificationService`)으로 책임을 분리했습니다.

### 2.2. 주요 구현 기능 요약

| 영역 | 구현된 핵심 기능 |
| :--- | :--- |
| **캘린더 (`CalendarScreen`)** | • 하단 드래그 핸들 기반 **3단계 반응형 높이 조절**(2주 / 한달 / 확장, `220ms` 자석 스냅) 및 뷰포트 전체 채움<br>• 셀 높이 비례 동적 일정 배지 배치 및 오늘 날짜 둥근 사각형 테두리 하이라이트<br>• 단일·종일(All-day)·반복 일정(`n`일/주/개월/년, 다중 요일, 말일 보정, 종료일/횟수 제한, 단일/이후/전체 수정·삭제)<br>• 다중 `#태그` OR 필터, `할 일` 연동 표시(완료 취소선), 실시간 키워드 검색 |
| **할 일 (`TodoScreen`)** | • `[진행 중]`(기본 펼침) / `[완료됨]`(기본 접힘) 섹션 분리 및 헤더 전체 영역 터치 토글<br>• 마감일·시간 기준 자동 정렬(기한 없음 하단, 기한 초과 강조), 세부 항목(Sub-task) 개별 체크<br>• 일정과 통일된 반복 주기 및 하루 시작 시간 기준 자동 재활성화, 사전 알림 설정 |
| **상황·체크리스트 (`SituationScreen`)** | • **태그와 역할 분리**: 상황 이름(`name`) 단일 식별 체계로 일정과 1:1 매핑<br>• 커스텀 아이콘·색상, 롱프레스 순서 변경, 다중 선택 일괄 삭제, 항목 드래그 정렬 및 스와이프 체크<br>• 체크리스트 100% 완료 시 캘린더 자동 기록 (**30분 이내 재완료 시 확인 바텀시트**, 30분 초과 시 별도 기록 자동 추가) |
| **네이티브 알림 (`NotificationService`)** | • `flutter_local_notifications` 기반 OS 헤드업 푸시 알림(앱 종료 상태 동작, 재부팅 후 유지)<br>• 일정 사전 준비시간 알림(단일 미래 일정 및 반복 일정 향후 14일) 및 할 일 사전 마감 알림<br>• 알림 탭 시 해당 일정의 상황 체크리스트 또는 할 일 탭으로 딥링크 이동 |
| **Google 연동 & 백업 (`GoogleSyncService`, `StorageService`)** | • 점진적 OAuth 권한 인가(`email` 로그인 후 기능별 `calendar`, `tasks`, `drive.appdata` 요청)<br>• Calendar(`primary`) ↔ `Schedule` 양방향 동기화 (`RFC 5545 RRULE`, `extendedProperties.private`, 색상 1~11 매핑, 종일 일정, `Latest Wins` 충돌 해결)<br>• Tasks(`@default`) ↔ `TodoItem` 양방향 동기화 (`--- Bygo Info ---` 구분선으로 기존 사용자 메모 보존)<br>• Drive 숨김 폴더(`appDataFolder`) 24시간 주기 자동 백업(최신 5개 롤링 보관) 및 선택 복원<br>• 로컬 JSON 파일 다운로드 폴더 자동 저장 및 `file_picker` 원터치 복원 |

---

## 3. 타임라인으로 보는 개발 여정 (2026.09 ~ 2026.12)

### Phase 1. MVP 구축 및 캘린더·체크리스트 인터랙션 완성 (2026.09 ~ 2026.10)
- **초기 스캐폴딩 & MVP (`02f1628` ~ `56a706b`)**: 외출 소지품 체크리스트와 기본 캘린더 CRUD, 햅틱 피드백, `PageView` 기반 좌우 스와이프 네비게이션, 설정 탭(테마·블랙앤화이트·로컬 백업)을 구현했습니다.
- **캘린더 UX & 반복 일정 엔진 (`a1766f0` ~ `5174eb5`)**:
  - 드래그 핸들로 `2주 / 한달 / 확장` 3단계로 스냅되는 달력 UI를 구축했습니다.
  - 반복 일정을 미리 전개해 저장하는 대신 날짜 기준 $O(1)$으로 발생 여부를 판별하는 `occursOn`과 예외 날짜(`excludedDates`) 구조를 도입했습니다.
  - 준비시간 자동 포커싱, 일정 정각 체크리스트 자동 리셋, 100% 완료 시 캘린더 자동 기록까지 일련의 외출 라이프사이클을 연결했습니다.

### Phase 2. 할 일 탭 통합 및 도메인 구조 정돈 (2026.11.02 ~ 11.03)
- **할 일(To-Do) 탭 신설 (`63312de`)**: 독립된 할 일 탭을 만들고 캘린더 화면에서도 마감일 기준 할 일과 완료 취소선을 함께 볼 수 있도록 연동했습니다.
- **태그와 상황의 역할 분리 (`935cd7a`)**: 초기에는 태그와 외출 상황이 섞여 있었으나, **태그 = 일정 다중 분류·필터링**, **상황 = 외출 체크리스트 1:1 매핑**으로 역할을 명확히 분리하면서 모델과 UI가 훨씬 깔끔해졌습니다.
- **통합 반복 체계 & 하루 시작 시간 통일 (`10d54d5`, `e4641c0`)**: 일정과 할 일의 반복 주기(`n`일/주/개월/년)와 종료 조건 3종을 일원화하고, 설정된 `dailyResetTime`(0~23시)에 체크리스트 초기화와 반복 할 일 재활성화가 함께 동작하도록 통합했습니다.

### Phase 3. 네이티브 푸시 알림 & Google 클라우드 양방향 동기화 (2026.11.04 ~ 11.07)
- **인앱 배너 → OS 네이티브 푸시 알림 전환 (`19a2ae5`)**:
  - 앱이 종료된 상태에서도 외출 준비 알림을 받을 수 있도록 `MaterialBanner`를 제거하고 `flutter_local_notifications`의 `zonedSchedule`로 전환했습니다.
  - 이 과정에서 Gradle 9 환경의 Kotlin/Java JVM 타깃 충돌, `core library desugaring` 필수 요구, `kotlin-android` 플러그인 누락 문제를 순차적으로 해결해 Android 빌드를 안정화했습니다.
- **체크리스트 재완료 정책 고도화 (`79f90ef`)**: 하루에 같은 외출을 두 번 할 때 이전 기록이 덮어씌워지는 문제를 개선해, 직전 완료 후 **30분 이내는 확인 바텀시트(기존 시간 갱신 / 새 기록 추가)**, **30분 초과는 새 기록 자동 추가**로 분기했습니다.
- **Google Calendar · Tasks · Drive 연동 (`c75f8f2` ~ `118f2d1`)**:
  - 점진적 권한 인가, `RFC 5545 RRULE` 양방향 변환, `extendedProperties.private` 커스텀 속성 보존, Tasks `Notes` 구분선 공존, Drive `appDataFolder` 5버전 롤링 백업을 구현했습니다.
  - 수동 동기화 5초 쓰로틀링, 편집 후 백그라운드 2초 디바운스, 사용자 친화적 오류 메시지 정돈(`formatSyncError`)을 적용했습니다.
- **Google Calendar 400 에러 해결 & 종일 일정 지원 (`eb842e9`)**:
  - 생일·공휴일 등 `start.date` 기반 종일 일정이 `dateTime`과 충돌하던 문제와 UTC 변환 시 KST 오전 일정의 요일이 밀려 `BYDAY`와 어긋나던 문제를 해결하고, 단말기 IANA 타임존 명시 및 개별 일정 오류 격리를 적용했습니다.

### Phase 4. 캘린더 레이아웃 고도화 및 코드 리뷰 기반 안정성 전면 보강 (2026.12.06 ~ 12.19)
- **캘린더 셀 가독성 개선 & 위젯 테스트 (`fcadba1`, `00db30f`)**: 날짜 숫자를 셀 상단에 고정하고 남은 세로 공간에 맞춰 배지를 동적으로 배치하며, 오늘 셀 테두리 하이라이트와 뷰포트 채움을 위젯 테스트(`calendar_cell_widget_test.dart`)로 고정했습니다.
- **정적 코드 리뷰 + 실코드 교차 검증 후 일괄 보강 (`ef32abb`)**:
  - Notion에 기록한 2차 코드 리뷰(High 2, Medium 3, Low 1)를 로컬 코드와 대조하면서, 리뷰가 짚은 취약점과 함께 **실사용에서 바로 체감될 수 있는 추가 버그 5건**을 발굴해 함께 수정하고 회귀 테스트를 구축했습니다.

---

## 4. 개발 중 마주한 핵심 트러블슈팅 & 설계 회고

### ① Google Calendar 동기화 `400 Bad Request` 연쇄 오류
- **문제**: 종일 일정(`start.date`)에 `dateTime`을 덮어쓰거나, 반복 일정에 `timeZone`이 빠지거나, KST 오전 일정을 `.toUtc()`로 변환하면서 요일이 전날로 밀려 `RRULE BYDAY`와 불일치할 때 400 에러가 발생했습니다.
- **해결**: `Schedule.isAllDay`를 모델에 정식 도입해 종일 일정은 `start.date` / `end.date(+1일)`만 전송하고, 시간 지정 일정은 `FlutterTimezone`으로 얻은 IANA 타임존을 명시했습니다. 또한 시스템/읽기 전용 일정에서 `update` 실패 시 `patch`로 폴백하고, 둘 다 실패해도 해당 항목만 격리해 전체 동기화가 중단되지 않도록 방어했습니다.

### ② 오프라인 Soft Delete(Tombstone)가 재시작 후 증발하던 문제
- **문제**: 두 가지 경로가 겹쳐 삭제 동기화가 깨지고 있었습니다.
  1. `GoogleSyncService`에서 원격 `delete()`가 실패(네트워크 오류, 500 등)해도 예외를 삼킨 뒤 로컬 tombstone을 삭제해 버려 다음 동기화 때 원격 항목이 부활.
  2. `main.dart`의 `_loadInitialData()`가 로드 직후 `where((s) => !s.isDeleted)`로 미리 걸러 버려, 오프라인 삭제 후 앱을 재시작하면 원격 삭제 요청 자체가 실행되지 않음.
- **해결**:
  - `main.dart`에서는 `isDeleted` 항목을 메모리에 유지하고(UI·알림·라이프사이클은 이미 `!isDeleted` 필터링),
  - `GoogleSyncService`에서는 원격 삭제가 **성공하거나 `404`/`410`(이미 삭제됨)일 때만** tombstone을 정리하고, 그 외 오류에서는 `survivors`에 남겨 다음 동기화에서 재시도하도록 수정했습니다.

### ③ 로컬 저장소 손상 데이터 보호 & 원자적 백업 복원
- **문제**: `SharedPreferences` JSON 파싱 오류 시 빈 목록을 반환해 다음 저장에서 원본 데이터가 덮어씌워질 위험이 있었고, `importBackupJson()`은 `schedules → situations → todos`를 순서대로 저장해 중간 섹션 오류 시 부분 덮어쓰기가 가능했습니다.
- **해결**:
  - `StorageLoadResult<T>`를 도입해 JSON/항목 손상 시 원본 문자열을 `<key>_corrupted_backup`에 보존하고, 정상 항목은 항목 단위 `try/catch`로 최대한 살려냅니다.
  - `importBackupJson()`은 **전체 섹션 선파싱·검증 → 기존 키 스냅샷 → 저장 및 실패 시 즉시 롤백** 구조로 개편해 원자성을 보장했습니다.

### ④ Google API 페이지네이션 & RRULE `BYMONTHDAY=-1` 오버플로우
- **문제**: Tasks API는 완료·삭제 포함(`showCompleted`, `showHidden`, `showDeleted`) `maxResults: 100` 단일 호출이라 누적 할 일이 100건을 넘으면 누락되고, `BYMONTHDAY=-1` 파싱 시 `DateTime(year, month, 31)`을 호출해 2월 28일이 3월 3일로 넘어가는 날짜 오버플로우가 있었습니다.
- **해결**: Calendar · Tasks · Drive 목록 조회 전체에 `nextPageToken` 루프를 적용했고, `Schedule.repeatMonthEnd` 필드를 도입해 `daysInMonth`로 안전하게 보정하고 왕복 변환을 유지하도록 수정했습니다.

### ⑤ 비반복 미래 일정 알림 미예약 & Drive Mock Fallback 정리
- **문제**: `NotificationService`가 비반복 일정에 대해 `maxDays = 1`(오늘 하루)만 검사해 내일 이후 등록한 단일 일정 알림이 예약되지 않았고, `GoogleSyncService`의 Drive 백업에는 미인증 시 가짜 ID(`mock_drive_backup_...`)를 반환하는 코드가 남아 실제 백업 없이 24시간 쿨다운이 갱신될 수 있었습니다.
- **해결**: 순수 함수 `computeScheduleNotificationDays()`로 단일 미래 일정 날짜를 직접 계산하도록 고치고, Drive 미인증 시 `null` / `[]`를 반환하도록 mock fallback을 완전히 제거했습니다.

---

## 5. 품질 검증 현황 (2026-12-19 기준)

최근 수정(`ef32abb`) 이후 정적 분석과 전체 테스트를 로컬 환경에서 직접 실행해 통과를 확인했습니다.

- **정적 분석**: `flutter analyze` → **`No issues found!`**
- **단위·위젯 테스트**: `flutter test` → **27 / 27 전체 통과**
  - `test/calendar_cell_widget_test.dart`: 캘린더 셀 레이아웃, 오늘 테두리, 동적 배지, 뷰포트 채움
  - `test/notification_unit_test.dart`: 할 일/일정 준비시간 계산, 비반복 미래 일정·종일·삭제·반복 일정 알림 날짜 계산
  - `test/storage_service_test.dart`: 손상 JSON 원본 백업, 부분 손상 격리, 백업 중간 섹션 오류 차단, 저장 실패 롤백, `version: 3` 왕복
  - `test/google_sync_service_test.dart`: Calendar/Tasks 삭제 실패(500) tombstone 보존 및 `404`/`410` 정리, `nextPageToken` 다중 페이지(Tasks 105개 포함), Drive 미인증 처리, RRULE `BYMONTHDAY=-1` 짧은 달 보정
  - `test/widget_test.dart`: 기본 스모크 테스트

---

## 6. 앞으로의 로드맵

Notion 로드맵과 코드 리뷰 후속 과제를 기준으로 다음 단계를 계획하고 있습니다.

- [ ] **실기기 & 빌드 검증**: `flutter build apk --debug` 확인, 실기기에서 Google 계정 토큰 만료·권한 거부·네트워크 단절 E2E 검증, Android 알림 권한 거부·재부팅 후 예약 유지 검증
- [ ] **CI 파이프라인 구축**: `.github/workflows`에 `flutter analyze` / `flutter test` 자동 실행 품질 게이트 추가
- [ ] **홈 화면 네이티브 위젯**: 앱을 열지 않고도 홈 화면에서 오늘 준비 일정과 체크리스트를 확인·체크할 수 있는 위젯 연동
- [ ] **AI 기능 및 UX 고도화**: 자연어 일정 등록, 외출 목적별 소지품 체크리스트 추천, 마이크로 인터랙션 및 다국어(i18n) 지원 검토

---

### 마치며

"외출 소지품 체크리스트"라는 작은 아이디어에서 출발해 캘린더, 할 일, 네이티브 알림, Google 3종 API 동기화, 그리고 코드 리뷰 기반의 데이터 안전성·회귀 테스트 체계까지 단계적으로 키워 온 과정이었습니다. 기능 구현 자체보다 **오프라인 삭제의 생존 주기, 백업 복원의 원자성, 타임존과 반복 규칙의 경계 조건**처럼 눈에 잘 띄지 않는 엣지 케이스를 짚고 테스트로 고정하면서 앱의 완성도가 한 단계 올라갔다는 점이 가장 큰 수확입니다.
