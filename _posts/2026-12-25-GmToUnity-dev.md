---
title: "[GmToUnity] 2026-12-25 개발일지 (Roll_to_Merge!! 실프로젝트 테스트, 트랜스파일 안정성·GmPrefabLibrary·좌표/클릭 규칙 개선)"
date: 2026-12-25 03:35:00 +0900
categories: [Projects, GmToUnity]
tags: [GmToUnity, DotNet8, Avalonia, Roslyn, Unity, GameMakerStudio2, Gemini, 개발일지]
---

# [GmToUnity] 2026-12-25 개발일지 (Roll_to_Merge!! 실프로젝트 테스트, 트랜스파일 안정성·GmPrefabLibrary·좌표/클릭 규칙 개선)

## 1. 오늘의 목표

이전 커밋(`5a7d441`)에서 확장 리소스 파이프라인(Sound/Tileset/Font/Path/Shader/AnimCurve/Sequence), 보안·캐시(`FileTranspilationCache`), 설정 영속화, Unity 브릿지 고도화를 마친 뒤, 실제 GMS2 프로젝트 **`Roll_to_Merge!!`**(47 sprites, 42 objects, 13 rooms)로 전체 변환 및 Unity 임포트를 진행하며 발견한 다음 과제들을 해결했습니다.

1. **저장소 정리**: `5a7d441`에 잘못 포함된 `Microsoft/Windows/PowerShell/ModuleAnalysisCache` 추적 해제 및 `.gitignore` 추가
2. **LLM 트랜스파일 안정성 및 Desktop UX 보강**: 타임아웃으로 인한 누락 스텁 방지, 한 줄 C# 응답 가독성 개선, 배치 실패 요약, 로그 복사/내보내기, 상단 툴바 잘림 수정
3. **Roslyn 오탐 제거 및 실프로젝트 `42/42` 통과**: `obj_settings`의 `Screen` 미인식(CS0103) 오탐 해결 및 캐시 복원 Export 확인
4. **툴 차원의 런타임·프롬프트 근본 수정**: `InstanceCreateLayer`/`InstanceCreateDepth` 투명 오브젝트 생성 문제(`GmPrefabLibrary`), 커서 화면 이탈(`GmsYToUnityY`), 버튼 클릭 미작동(`OnMouseDown`) 규칙 개선

오늘은 위 이슈 수정부터 커밋(`aaf6a5e`), 노션 `GmToUnity` 문서 동기화까지 정리했습니다.

---

## 2. 작업 내용

### 2-1. `.gitignore` 정리 및 트랜스파일 안정성·Desktop UX 개선 (`aaf6a5e`)
- **PowerShell 캐시 추적 해제**: `.gitignore`에 `Microsoft/`를 추가하고, `git rm --cached Microsoft/Windows/PowerShell/ModuleAnalysisCache`로 Git 추적을 해제했습니다(로컬 파일 유지).
- **기본 타임아웃 상향 및 일시적 오류 자동 재시도**:
  - `LlmProviderSettings.TimeoutSeconds` 기본값을 `120`초 → `240`초로 상향했습니다.
  - `SelfHealingTranspilationPipeline`에 `CallTranspilerWithRetryAsync`를 추가해 `Timeout`, `HTTP 429/500/502/503/504`, `rate limit`, `resource exhausted`, `Service Unavailable` 등 일시적 오류 발생 시 `2s` → `5s` 간격으로 최대 2회 자동 재시도하도록 했습니다.
- **한 줄 C# 응답 자동 포맷팅**: `StructuredTranspileParser.FormatCSharpIfSingleLine()`을 추가해 LLM이 줄바꿈 없이 한 줄로 반환한 유효한 C# 코드를 Roslyn `NormalizeWhitespace()`로 자동 정렬하도록 했습니다.
- **실패 요약 및 로그 복사/내보내기**:
  - `TranspileProgressViewModel`의 `Transpile All` 완료 로그에 실패 개수와 `[FAILED SUMMARY]`(리소스명, 클래스명, 실패 사유)를 출력하도록 추가했습니다.
  - 로그 패널 헤더에 `Copy Log`(클립보드 복사)와 `Export Log...`(`.txt`/`.log` 파일 저장) 버튼을 추가했습니다.
- **상단 툴바 잘림 수정**: `MainWindow.axaml`의 `MinWidth`를 `1060`으로 조정하고 버튼 `Padding`/`Margin`과 `PPU` 입력창 폭(`120` → `104`)을 줄여 우측 `LLM Settings` 버튼이 잘리지 않도록 개선했습니다.

### 2-2. Roslyn 스텁 보강 및 `Roll_to_Merge!!` `42/42` 통과 확인
- **`UnityEngine.Screen` 스텁 추가 (`UnityEngineStubSource.cs`)**: `Roll_to_Merge!!` 배치 실행 결과 `41/42`가 44초 만에 통과하고 유일하게 `obj_settings`만 `CS0103: 'Screen' 이름이 현재 컨텍스트에 없습니다.`로 4회 재시도 후 실패했습니다. 표준 `UnityEngine.Screen`, `FullScreenMode`, `Resolution` 스텁을 추가해 오탐을 제거했습니다.
- **재검증 및 Export 확인**:
  - `obj_settings` 단독 재변환이 **1회 1초** 만에 Roslyn 검증을 통과했습니다.
  - 재시작 직후 `.yyp` 로드 시 디스크 캐시가 자동 로드되지 않아 처음 내보내기에서 `stubs: 41`이 발생했으며, `Transpile All`을 실행해 **42/42 캐시 복원(추가 API 호출 0회)** 후 재내보내기로 **`stubs: 0`**을 확인했습니다.

### 2-3. API 비용 원인 분석 및 모델 권장 기준 정리
- `Roll_to_Merge!!`처럼 오브젝트가 42개인 프로젝트는 `Transpile All` 1회에 최소 42회, `Max Repairs = 3`으로 Self-Healing이 돌면 최대 168회까지 호출됩니다.
- 타임아웃이 난 요청도 서버에서 생성된 출력·Thinking 토큰이 과금될 수 있어, 기본 배치에는 비용이 낮은 **`gemini-3.5-flash-lite`** (또는 **`gemini-3.1-flash-lite`**) + `Max Repairs = 1`을 쓰고, 실패하거나 복잡한 오브젝트만 **`gemini-3.8-flash`**로 개별 재변환하는 2단계 워크플로우로 정리했습니다.

### 2-4. `GmPrefabLibrary` 추가 — `instance_change`/`instance_create_layer` 소실 해결 (`aaf6a5e`)
- `Dot11.cs` 확인 결과, 이동 시 `InstanceCreateLayer<TTarget>(posX, posY)` 후 `instance.InstanceDestroy()`를 호출하는데, 기존 `GmBehaviour.InstanceCreateLayer`/`InstanceCreateDepth`가 프리팹이 아닌 **빈 투명 `GameObject`(`sprite == null`)**를 생성해 물체가 화면에서 사라지는 구조적 버그가 있었습니다.
- 기존 `GmAudioLibrary`와 동일한 패턴으로 **3곳을 수정**해 툴 차원에서 해결했습니다.
  - `unity-bridge/Runtime/GmPrefabLibrary.cs` 신규 추가 (`objectName`, `className`, `prefab` 직렬화 및 `Awake()` 자동 등록)
  - `unity-bridge/Runtime/GmRuntime.cs`에 `RegisterPrefab`, `TryGetPrefab<T>`, `GetPrefab`, `ClearPrefabs` 추가
  - `unity-bridge/Runtime/GmBehaviour.cs`의 `InstanceCreateLayer<T>`/`InstanceCreateDepth<T>`가 등록된 프리팹을 먼저 `Instantiate`하고 미등록 시에만 기존 빈 `GameObject`로 폴백하도록 수정
  - `unity-bridge/Editor/GmToUnityImporter.cs`, `GmToUnity.Core.csproj`, `RuntimeSourceProvider.cs`에 `GmPrefabLibrary` 자동 부착 및 번들 포함 반영 (`Bridge: 5 → 6 Runtime + 2 Editor`)

```csharp
// GmBehaviour.cs — 등록된 프리팹 우선 생성, 미등록 시 빈 GameObject 폴백
if (GmRuntime.TryGetPrefab<T>(out var prefab) && prefab != null)
{
    go = UnityEngine.Object.Instantiate(prefab, new Vector3(spawnX, spawnY, 0f), Quaternion.identity);
    go.name = typeof(T).Name;
    var existingSr = go.GetComponent<SpriteRenderer>();
    if (existingSr != null && !string.IsNullOrEmpty(layerName))
    {
        existingSr.sortingLayerName = layerName;
    }

    var existingInstance = go.GetComponent<T>();
    return existingInstance != null ? existingInstance : go.AddComponent<T>();
}
```

### 2-5. 절대 Y 좌표 및 마우스 클릭 규칙 개선 (`aaf6a5e`)
- **커서 화면 이탈 원인 확인**: `Dot11Cursor`~`Dot55Cursor`, `ObjCursor`가 `y = -448f / Ppu`처럼 절대 Y에 음수를 대입해 카메라 뷰포트(`y ∈ [0, +roomHeight/Ppu]`) 아래 밖으로 사라졌습니다.
- **씬 이동 버튼 무반응 원인 확인**: `ObjStart.cs`가 `PlaceMeeting<ObjStart>(x, y)`(자기 자신 제외이므로 항상 `false`)로 변환되어 Start 버튼 클릭이 동작하지 않았습니다.
- **툴 차원의 근본 수정**:
  - `GmRuntime.GmsYToUnityY(float gmsY, float pixelsPerUnit = 32f)` 헬퍼를 추가했습니다(`cam.orthographicSize * 2f - (gmsY / ppu)`).
  - `GmlPromptBuilder.cs`에 **절대 Y 대입 → `GmRuntime.GmsYToUnityY(...)`**, **마우스 클릭 이벤트 → `private void OnMouseDown()`** 규칙을 추가했습니다.
- **역할 경계 정리**: `dot_11`~`dot_66` 6개 오브젝트가 전역 변수를 공유하며 `instance_change`로 교체되는 주사위 이동 로직처럼 게임 고유 규칙은 툴에서 억지로 맞추기보다 변환된 Unity 프로젝트에서 직접 정리(예: 단일 `DiceController` 통합)하는 것으로 결론지었습니다.

### 2-6. 문서 및 노션 동기화
- 커밋 `aaf6a5e` 반영 후 노션 `GmToUnity` 페이지 `구현 현황`을 `2026-12-25` 기준으로 최신화했습니다.

---

## 3. 검증 결과

| 검증 항목 | 결과 |
| --- | --- |
| Debug 전체 솔루션 빌드 (`Core`, `Cli`, `Desktop`, `Core.Tests`) | 통과 (오류 0, 경고 0) |
| `GmToUnity.Core.Tests` (Unity 2022.3 / Unity 6 C# 9 엄격 컴파일 포함) | 통과 (`84/84`) |
| `Roll_to_Merge!!` 전체 트랜스파일 (`42` objects) | 통과 (`42/42`, 실패 0, 캐시 복원 42) |
| `RollToMergeUnity3` / `RollToMergeUnity4` 패키지 내보내기 | 완료 (47 sprites, 42 scripts, `stubs: 0`) |
| `GmPrefabLibrary` 포함 Runtime 브릿지 파일 수 테스트 기대값(`5 → 6`) | 통과 |
| `obj_settings` (`UnityEngine.Screen` 스텁 추가 후) | 통과 (1회, 1초) |
| `git commit` (`aaf6a5e`) 및 노션 문서 동기화 | 완료 (미푸시) |
