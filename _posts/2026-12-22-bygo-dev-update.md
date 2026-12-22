---
title: "[Project Bygo] 2026-12-22 개발일지 (빌드 검증 · 체크리스트 독립화 · 캘린더 UX 개편 · main 반영)"
date: 2026-12-22 14:45:00 +0900
categories: [Projects, Bygo]
tags:
  - Flutter
  - Dart
  - ProjectBYGO
  - 개발일지
  - UX개선
  - GoogleCalendarAPI
---

# [Project Bygo] 2026-12-22 개발일지 (빌드 검증 · 체크리스트 독립화 · 캘린더 UX 개편 · main 반영)

> **저장소**: [dlrmsah0603-rgb/ProjectBygo](https://github.com/dlrmsah0603-rgb/ProjectBygo)  
> **반영 브랜치**: `develop` / `main` @ `39608e0` (원격 동기화 완료)  
> **관련 커밋**:  
> - `8811a38` — `feat: 일정 종료 시간, 캘린더 기본 필터 개편·상태 유지 및 종료 확인 추가`  
> - `f811441` — `feat(calendar): 일정별 체크리스트 독립 진행도 분리 및 필터·드래그 UX 개선`  
> - `39608e0` — `todo 추가`

---

## 1. 작업 배경

앞선 글의 잔존 위협 해소(`16c2558`) 이후, 다음 순서로 작업을 마무리했습니다.

1. **Android 디버그 APK 빌드 검증** 및 `develop` → `main` 1차 반영
2. 프로젝트 루트 `TODO.md` 신설 및 코드 전수 점검(기구현 항목 정리)
3. 설계 고민 없이 바로 구현 가능한 UX 개선 + todo의 **Priority 1(일정별 체크리스트 독립 진행도 분리)** 구현
4. 실기기 QA 피드백 반영 후 최종 `main` 병합 및 push

---

## 2. 세부 구현 내역

### 2.1. Android 디버그 APK 빌드 검증 및 `16c2558` 반영

- `flutter build apk --debug` 성공 (`build/app/outputs/flutter-apk/app-debug.apk`, `104.7s`)
  - 참고 경고: `file_picker`, `flutter_timezone` 플러그인의 KGP 적용 관련 향후 Flutter 버전 업그레이드 권고
- `develop`(`16c2558`)을 `main`으로 fast-forward 병합 및 원격 push 완료

### 2.2. 일정 종료 시간, 캘린더 기본 필터 개편 · 상태 유지, 종료 확인 (`8811a38`)

- **일정 종료 시간 (`Schedule.endTime`)**
  - `endTime`, `hasEndTime`, `timeDisplayText`(`종일` / `HH:mm ~ HH:mm` / `HH:mm`), 자정 넘김 보정 포함 `endDateTimeForDay()` 추가
  - 단일 시각 일정(약 먹기, 결제 등)의 입력 부담을 줄이기 위해 **선택(옵션)**으로 유지하고, 종일 전환 시 자동 해제
  - `GoogleSyncService`에서 `extendedProperties.private['hasEndTime']` 기록 및 `endTime` 양방향 매핑 적용 (미지정 시 기존대로 `시작 + 1시간` 업로드, 로컬에서는 `null` 유지)
- **캘린더 기본 필터 개편**
  - 태그 칩 미선택 기본 상태에서 태그 없는 일정을 포함한 전체 일정을 표시하고, 특정 `#태그` 선택 시에만 필터링하도록 단순화
- **캘린더 뷰 상태 영속성**
  - `CalendarScreen`에 `AutomaticKeepAliveClientMixin`을 적용해 탭 전환 시 상태 유지
  - `StorageService`(`SharedPreferences`)에 높이 단계(`twoWeeks` / `month` / `expanded`), 선택 태그, 할 일 표시 여부를 저장해 앱 재실행 시에도 복원
- **앱 종료 전 확인 1회 (`PopScope`)**
  - 루트 `Scaffold`에 `PopScope(canPop: false)` 적용(첫 뒤로가기 시 `"뒤로 버튼을 한 번 더 누르면 종료됩니다."` 스낵바, 2초 이내 재입력 시 `SystemNavigator.pop()`)

### 2.3. 일정별 체크리스트 독립 진행도 분리 & 실기기 QA 반영 (`f811441`)

설계 인터뷰를 통해 분리 기준을 확정했습니다.
- **분리 단위**: `scheduleId` + 날짜(`yyyy-MM-dd`) — 반복 일정도 어제·오늘·내일이 서로 영향을 주지 않음
- **템플릿 연동**: `Situation.items` 원본을 실시간 참조하되 체크된 항목 ID만 일정별로 저장(`checkedItemIdsByDate`)
- **원본 격리**: 완료 기록은 정각에 초기화하지 않고 유지하며, 일정 바텀시트는 드래그 정렬을 제거한 **체크/해제 전용**으로 제한

```dart
// lib/models/schedule_model.dart
Map<String, List<String>> checkedItemIdsByDate; // 'yyyy-MM-dd' -> checked ChecklistItem IDs

int checkedCountForDate(DateTime day, Iterable<String> validItemIds) {
  final validSet = validItemIds.toSet();
  if (validSet.isEmpty) return 0;
  return checkedItemIdsForDate(day).where(validSet.contains).length;
}
```

- `GoogleSyncService._googleEventToSchedule()`에서 원격 일정 업데이트 병합 시 로컬 `checkedItemIdsByDate` 보존
- 반복 일정 `이 일정만 변경` / `이후 일정 변경` 시 동일 상황이면 체크 기록 승계, 상황 변경 시 초기화
- **실기기 QA 피드백 반영**
  1. `[상황·체크리스트]` 탭(`situation_screen.dart`) 및 홈 위젯 패널(`main.dart`)에서 100% 완료로 캘린더에 자동 추가/갱신되는 기록 일정이 당일 **전체 체크 상태(`준비 완료 🎉`)**로 들어가도록 수정
  2. 상단 필터 바를 **`[할 일] | [전체] [#태그...]`** 순으로 재배치하고 세로 구분선 추가 (`[할 일]` 해제 시에도 `[전체]` ON을 유지해 시각적 혼동 해소)
  3. 2주 뷰에서 드래그로 높이를 늘릴 때 실시간 높이(`_dragHeightOverride`)가 중간 임계값 `(hTwo + hMon) / 2`를 넘는 즉시 `CalendarFormat.twoWeeks ↔ CalendarFormat.month`로 전환되도록 개선

---

## 3. 검증 및 배포 결과

- **정적 분석 (`flutter analyze`)**: `No issues found!`
- **전체 테스트 (`flutter test`)**: **`39 / 39 All tests passed!`**
  - 기존 30건 + 종료 시간/필터·상태 유지/체크리스트 독립 진행도 테스트 9건 추가
- **Android 디버그 APK 빌드**: `flutter build apk --debug` 성공 (`app-debug.apk`)
- **실기기 수동 검증**: 체크리스트 독립성, 자동 완료 기록 전체 체크 반영, 종료 시간, 필터·높이 유지, 실시간 드래그 전환, 뒤로가기 2회 종료 모두 정상 확인
- **원격 반영**: `origin/develop` 및 `origin/main` 모두 `39608e0`으로 fast-forward 동기화 완료

---

## 4. 다음 TODO

- 가벼운 할 일 (리프레시 태스크)
- 공휴일 표시 (대체공휴일 포함)
- 버그 리포트 메일 자동 첨부 / 포맷 작성
- 홈 화면 네이티브 위젯 (Android `AppWidgetProvider`)
- 습관(Habit), 다중 계정 필터링, AI(Gemini Flash) 연동, 다국어 지원 검토
