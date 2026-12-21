---
title: GameMaker to Unity 하이브리드 AI 변환기 개발기
date: 2026-12-22 01:32:00 +0900
categories: [Projects, GmToUnity]
tags: [tool, dotnet, unity, gamemaker, llm, roslyn]
---

# [GmToUnity] GameMaker Studio 2 프로젝트를 Unity로 — 결정론적 파서와 LLM·Roslyn 자가 수정 변환기 개발기

> **Repository**: [dlrmsah0603-rgb/GmToUnity](https://github.com/dlrmsah0603-rgb/GmToUnity)  
> **개발 기간**: 2026.12.11 ~ 2026.12.21 (진행 중)  
> **기술 스택**: C#, `.NET 8.0`, Avalonia UI (`11.2.5`, `CommunityToolkit.Mvvm`), `System.Text.Json`, `Microsoft.CodeAnalysis.CSharp` (`4.11.0` Roslyn), Gemini REST API, OpenAI-Compatible API (Ollama · vLLM · LM Studio), Unity Editor API (`2022.3 LTS` · `Unity 6`)

---

## 0. 필요성

코딩을 제대로 배우기도 전, AI도 상용화되기도 전에 Game Maker의 블록 코딩 방식을 이용해 제작한 게임의 변환을 위해 개발합니다.

## 1. 프로젝트 소개 및 기획 배경

GameMaker Studio 2(`.yyp` / `.yy` / `.gml`)로 제작한 2D 프로젝트를 Unity(C#)로 이식할 때는 생각보다 많은 반복 작업이 뒤따릅니다. 스프라이트 피벗과 충돌 박스(BBox)를 Unity의 PPU(Pixels Per Unit)와 Y-Up 좌표계로 다시 맞추고, 오브젝트 상속과 이벤트를 `MonoBehaviour`로 옮기고, 룸(Room)의 레이어와 인스턴스 배치를 씬(Scene)으로 재구성해야 합니다.

그렇다고 프로젝트 전체를 LLM에 통째로 맡기면 좌표·피벗·레이어 순서 같은 정형 데이터에서 환각(Hallucination)이 발생하기 쉽고, 반대로 순수 정적 트랜스파일러만으로 GML의 동적 타이핑과 런타임 패턴을 모두 대응하는 것도 비용이 큽니다.

**GmToUnity**는 이 문제를 풀기 위해 설계한 **하이브리드 AI 변환 데스크톱·CLI 도구**입니다.

- 스프라이트, 오브젝트 메타데이터, 룸, 레이어, 인스턴스 배치, 좌표계(`Y-Down → Y-Up`)·PPU 변환, 의존성 그래프 같은 **정형 데이터는 결정론적 파서**로 정확하게 추출해 중간 표현(`ProjectIr`)으로 만들고,
- `.gml` 스크립트·오브젝트 이벤트·룸 생성 코드 같은 **비정형 로직은 LLM으로 C# 변환**한 뒤 **Roslyn 컴파일러 API**로 구문·타입 오류를 정적 검증하고 자동 수정(Self-Healing)합니다.
- 최종 산출물은 `project_ir.json` + `Sprites/` + `Scripts/` + `Runtime/` + `Editor/` 단일 패키지로 내보내어, Unity 에디터 메뉴에서 한 번에 에셋·프리팹·씬으로 자동 생성할 수 있습니다.

---

## 2. 현재까지의 개발 결과 (핵심 기능 & 아키텍처)

### 2.1. 아키텍처: 결정론적 파서 + LLM/Roslyn 하이브리드 파이프라인

솔루션은 `.NET 8` 클린 아키텍처 기반으로 `Core` / `Cli` / `Desktop` / `Core.Tests`와 Unity 측 `unity-bridge`(`Runtime` · `Editor`)로 책임을 분리했습니다.

```text
[ GMS2 Project (.yyp / .yy / .gml) ]
        │
        ▼  1. GmsProjectLoader (결정론적 파싱, GMS 1.x / 2.0 호환)
[ ProjectIr (Y-Down → Y-Up 좌표·PPU 변환, 충돌 마스크, 의존성 그래프) ]
        │
        ▼  2. SelfHealingTranspilationPipeline (Gemini / OpenAI-Compatible / Mock)
[ LLM GML → C# 변환 ] ◀──(Roslyn 진단 피드백 재시도)──▶ [ RoslynCSharpValidator + UnityEngine 2D 스텁 ]
        │
        ▼  3. UnityPackageExporter (단일 출력 패키지 번들링)
[ project_ir.json | Sprites/ | Scripts/ | Runtime/ | Editor/ ]
        │
        ▼  4. GmToUnityImporter (Unity Editor 메뉴 실행)
[ Unity Sprites · Prefabs · Scenes 자동 생성 및 Build Settings 등록 ]
```

- **`src/GmToUnity.Core`**: GMS2 파서(`Parsing/`), GMS 입력 모델과 `ProjectIr`(`Models/`), 좌표·BBox 변환기(`CoordinateConverter`), LLM 클라이언트·프롬프트·Self-Healing 루프(`Transpiling/`), Roslyn 정적 검증기와 내장 `UnityEngine` 2D 스텁(`Validation/`), Unity 패키지 번들러(`Exporting/`)를 담당합니다.
- **`src/GmToUnity.Cli`**: 파싱, LLM/Dry-Run 변환(`--dry-run`, `--provider mock`, `--no-room-code`), Unity 패키지 일괄 내보내기(`--export-unity`)를 지원하는 커맨드라인 도구입니다.
- **`src/GmToUnity.Desktop`**: Avalonia UI 기반 크로스 플랫폼 데스크톱 앱으로, `TranspileSettingsViewModel` · `ProjectExplorerViewModel` · `TranspileProgressViewModel`로 분리된 MVVM 구조를 갖춥니다.
- **`unity-bridge/`**: Unity 2022.3 LTS 및 Unity 6 공통 호환 런타임 어댑터(`GmBehaviour`, `GmRuntime`)와 에디터 자동 임포터(`GmToUnityImporter`, `GmToUnityIrModels`)로 구성되며, `GmToUnity.Core`에 EmbeddedResource로 포함되어 내보내기 시 함께 배포됩니다.

### 2.2. 주요 구현 기능 요약

| 영역 | 구현된 핵심 기능 |
| :--- | :--- |
| **GMS2 파서 & IR (`GmsProjectLoader`)** | • GMS 2.3~2023(`1.x`) 및 GameMaker 2024+(`2.0`) 포맷 동시 호환(후행 쉼표·주석 허용)<br>• Sprite(멀티 프레임·Origin·BBox), Object(상속·이벤트), Script, Room(`GMRInstanceLayer`, `GMRTileLayer`, `GMRBackgroundLayer`, `GMRAssetLayer`, 중첩 `GMRFolderLayer` 재귀 파싱) 지원<br>• `CoordinateConverter` 기반 `Y-Down → Y-Up` 좌표 변환, PPU 스케일링, BBox → `BoxCollider2D` 오프셋/크기 변환(누락 폴백 및 역전 클램프)<br>• `DependencyGraphBuilder`로 오브젝트·스프라이트·타일셋·에셋 참조 그래프 추출 및 손상 `.yy` / `null` 배열 / 빈 `.gml` 예외 방어 |
| **LLM 트랜스파일러 & Self-Healing** | • `ILlmTranspiler` 추상화: Gemini REST API(Structured Output JSON Schema), OpenAI 호환 API(Ollama · vLLM · LM Studio · OpenAI), 오프라인 검증용 `MockLlmTranspiler`(`--dry-run`)<br>• Script, Object 이벤트, Room/Instance Creation Code(`RoomBootstrap`) 변환 및 누락 부모 오브젝트 `GmBehaviour` 자동 폴백<br>• Roslyn 컴파일 실패 시 진단 메시지(오류 코드·라인·사유)를 프롬프트에 주입해 최대 재시도 횟수(`MaxRepairAttempts`) 내에서 자동 수정 |
| **Roslyn 정적 검증 (`RoslynCSharpValidator`)** | • `Microsoft.CodeAnalysis.CSharp 4.11.0` 기반 C# 구문·의미 컴파일 검증<br>• Unity 미설치 환경에서도 검증 가능한 내장 `UnityEngineStubSource`(2D 물리·타일맵·애니메이터·오디오·카메라·코루틴·UI 포함) 및 로컬 Unity `Managed` DLL 경로 지정 옵션 지원<br>• 부모 클래스·정적 스크립트 소스를 함께 컴파일해 크로스 파일 상속·호출 정합성 검증 |
| **Avalonia 데스크톱 GUI (`GmToUnity.Desktop`)** | • 리소스 트리 탐색, Object 이벤트 전환, 좌우 GML/C# 비교 뷰어 및 우측 C# 직접 편집 + 단건 `Validate C#`<br>• PPU 변경 리로드, LLM 프로바이더(`Gemini` / `OpenAI-Compatible` / `Mock`)·엔드포인트·모델 설정 패널<br>• 선택/전체 변환, 취소, 하단 진행률 바(`ProgressBar`), 실시간 로그, `Export Unity Pkg...` 원클릭 번들 내보내기 |
| **Unity 패키지 & 에디터 브릿지 (`unity-bridge/`)** | • `GmBehaviour` / `GmRuntime`: GML 스타일 프로퍼티(`x`, `y`, `hspeed`, `vspeed`, `alarm[]`, `image_xscale` 등)와 헬퍼(`PlaceMeeting`, `InstanceCreateLayer`, `InstanceNearest`, `AudioPlaySound` 등) 제공<br>• `GmToUnityImporter`: 컴파일 중 임포트 가드(`EditorApplication.isCompiling`), 2패스 `StartAssetEditing`/`StopAssetEditing` + 동기 `Refresh()`로 스프라이트 PPU·커스텀 피벗·Point 필터 적용<br>• `SpriteRenderer` · `BoxCollider2D` · `Rigidbody2D` · 생성된 `GmBehaviour` 프리팹 자동 생성 및 `Y-Up` 씬·룸 부트스트래퍼·직교 카메라·Build Settings 등록 |

---

## 3. 타임라인으로 보는 개발 여정 (2026.12)

### Phase 1~3. 핵심 파이프라인 및 Unity 자동 임포터 초기 구현 (2026.12.11)
- **Phase 1~2 기반 구축 (`4f107e2`)**: `.NET 8` 솔루션 스캐폴딩, GMS 1.x/2.0 호환 결정론적 파서와 `ProjectIr`, `GmBehaviour`/`GmRuntime` 어댑터, Roslyn 정적 검증기, Gemini/OpenAI-호환 트랜스파일러 + Self-Healing 파이프라인, Avalonia 데스크톱 앱과 CLI, `SampleGms2Game` 샘플 프로젝트 및 26개 xUnit 테스트를 구현했습니다.
- **Phase 3 패키지 번들러 & Unity 브릿지 (`4b47713`, `2f10db6`)**: `unity-bridge/Editor/`에 Unity 2022.3 LTS / Unity 6 호환 자동 임포터를 작성하고 `UnityPackageExporter`와 EmbeddedResource로 통합했습니다. CLI `--export-unity`와 Desktop `Export Unity Pkg...`를 연결해 테스트를 30개로 확장하고 `TODO.md`에 후속 과제를 정리했습니다.

### 정적 코드 리뷰 및 보안·설계 경계 점검 (2026.12.15)
- **Notion 기록 정정 및 2차 정적 리뷰**: 저장소 전체 코드를 기준으로 Notion 프로젝트 설명을 실제 성격(GMS2 → Unity 변환 도구)에 맞게 정정하고, 입력·출력 경로 안전성, Roslyn 검증 범위, CLI API 키 처리, CI 부재를 정적 검토했습니다.
- **도출된 핵심 개선 과제 (High 2 / Medium 3 / Low 1)**:
  - **High**: `.yyp` 메인 경로 외에 스프라이트 프레임(`frameId`), 이벤트 파일명, 인스턴스 생성 코드 경로와 `UnityPackageExporter.ExportSprites()`의 출력 경로에 root containment 검사가 빠진 경로 탈출(Path Traversal) 위험
  - **Medium**: Roslyn 컴파일 성공과 런타임 안전성(샌드박싱/프롬프트 인젝션)의 신뢰 경계 구분, CLI `--api-key` 노출 주의, 미지원 리소스 범위 명시
  - **Low**: `.github/workflows` CI 품질 게이트 부재

### Phase 2 고도화: 드라이런, ViewModel 분리, 실전 호환성 강화 (2026.12.19)
- **환경 구축 & 베이스라인 확인 (`4e26a61`)**: 로컬에 `.NET 8.0.18` 런타임만 있고 SDK가 없어 `Microsoft.DotNet.SDK.8` (`8.0.428`)을 설치한 뒤 베이스라인(빌드 경고 0 / 오류 0, 테스트 30/30 통과)을 확보했습니다.
- **Step 1 — Mock(Dry-Run) 파이프라인 & 룸 부트스트래퍼**: API 키 없이 전체 파이프라인을 결정론적으로 검증하는 `MockLlmTranspiler`와 CLI `--dry-run`을 추가하고, Room/Instance Creation Code 트랜스파일(`TranspileRoomCreationCodeAsync`) 및 누락 부모 오브젝트 `GmBehaviour` 폴백을 구현했습니다.
- **Step 2 — `MainWindowViewModel` 리팩토링**: 808줄까지 커진 `MainWindowViewModel.cs`를 `TranspileSettingsViewModel`, `ProjectExplorerViewModel`, `TranspileProgressViewModel`로 분리하고, 컴파일드 바인딩 경로 정리와 진행률 바 추가, 미변환 항목 조회 시 스텁 역저장 부작용(`_suppressCodeWriteBack`) 차단을 완료했습니다.
- **Step 3 — GMS2 파서 실전 호환성 강화**: `GMRTileLayer`, `GMRBackgroundLayer`, `GMRAssetLayer`, 중첩 `GMRFolderLayer` 재귀 파싱과 `UsesTileset`/`UsesAssetSprite` 의존성 엣지를 추가했습니다. `GmsSprite.Bbox*`를 nullable로 전환해 누락 폴백·역전 BBox 클램프를 적용하고, `null` 배열·빈 `.gml`·손상된 `.yy`(`JsonException`) 방어를 보강했습니다.
- **Step 4 — 트랜스파일러·Unity Bridge 정합성 안정화**: `GmBehaviour` 주요 헬퍼를 `public`으로 승격해 정적 스크립트에서도 호출 가능하게 맞추고, `GmRuntime`에 `InstanceNearest<T>`·`AudioPlaySound`를 추가해 `GmlPromptBuilder`와 동기화했습니다. `UnityEngineStubSource`와 `GmToUnityImporter`의 2패스 스프라이트 임포트·컴파일 가드를 보강하고, Unity 2022.3 LTS / Unity 6 각각에 대한 C# 9 엄격 모드 시맨틱 컴파일 테스트를 추가해 **46/46 테스트 통과**를 달성했습니다.

### 문서 정합성 정리 (2026.12.21)
- **`TODO.md` 최신화 (`95b8883`)**: Phase 2 고도화에서 완료된 Room/Instance Creation Code 연동과 부분 완료 항목(TileLayer/BackgroundLayer 파싱, `GmRuntime` API 추가)을 실제 구현 상태에 맞게 정리했습니다.

---

## 4. 개발 중 마주한 핵심 트러블슈팅 & 설계 회고

### ① 드라이런 도입 직후 드러난 `GmBehaviour.DrawSelf()` `CS0506` 버그
- **문제**: 첫 `--dry-run` 실행 중 생성된 오브젝트 클래스가 `protected override void DrawSelf()`를 선언하면서 Roslyn 검증에서 `CS0506`(재정의할 수 없는 멤버) 오류가 발생했습니다. `GmlPromptBuilder` 시스템 프롬프트는 `override`를 안내하고 있었지만, 정작 `GmBehaviour.DrawSelf()` 선언에 `virtual` 키워드가 빠져 있었습니다.
- **해결**: `GmBehaviour.DrawSelf()`를 `protected virtual void DrawSelf()`로 수정하고, 프롬프트에 명시된 모든 `GmBehaviour` · `GmRuntime` API 시그니처를 실제로 호출해 컴파일하는 회귀 테스트(`Validate_AllPromptDocumentedGmBehaviourAndGmRuntimeApis_CompileWithZeroErrors`)를 추가해 프롬프트-런타임 간 드리프트를 원천 차단했습니다.

### ② 808줄 비대 ViewModel과 미변환 항목 조회 시 스텁 역저장 부작용
- **문제**: `MainWindowViewModel.cs` 하나에 설정, 트리 탐색, 에디터, 변환 진행 상태가 모두 몰려 유지보수가 어려웠고, 아직 변환하지 않은 오브젝트나 스크립트를 트리에서 클릭해 조회만 해도 에디터에 표시된 플레이스홀더 스텁이 `GeneratedCSharpCode` 프로퍼티에 역저장되어 "이미 변환된 코드"처럼 오염되는 부작용이 있었습니다.
- **해결**: 단일 책임 원칙에 따라 3개 서브 ViewModel로 분리하고, 에디터 표시 갱신 구간을 `_suppressCodeWriteBack` 플래그로 감싸 사용자가 실제로 코드를 수정했을 때만 모델에 반영되도록 바로잡았습니다.

### ③ Unity 2022.3 / Unity 6 시맨틱 컴파일 테스트로 잡은 `DestroyImmediate` & `WhenWritingNull` 이슈
- **문제**: 기존에는 `unity-bridge/Editor/` 소스에 대해 구문(Syntax) 파싱만 수행하고 있었는데, Unity 2022.3 LTS와 Unity 6 각각을 대상으로 C# 9 엄격 모드 **전체 시맨틱 컴파일 테스트**를 도입하자 두 가지 문제가 바로 드러났습니다.
  1. `UnityEngineStubSource`에 `Object.DestroyImmediate`가 누락되어 에디터 브릿지 시맨틱 검증이 실패.
  2. `ProjectIrSerializer`가 `JsonIgnoreCondition.WhenWritingNull` 정책을 사용하기 때문에 `spriteName == null`인 `obj_entity`는 JSON에서 `spriteName` 키 자체가 생략됨.
- **해결**: `UnityEngineStubSource`에 `DestroyImmediate`를 포함한 2D 핵심 타입들을 보강했고, DTO 키 정합성 테스트에서 `spriteName`을 가진 `obj_player`를 명시적으로 검증하도록 수정해 직렬화 계약을 분명히 했습니다.

### ④ Unity 에디터 스프라이트 임포트 타이밍과 컴파일 중 실행 위험
- **문제**: 새로 복사된 PNG 파일에 대해 `AssetDatabase.Refresh()` 없이 `TextureImporter`를 조회하면 임포터를 찾지 못하거나, `StartAssetEditing()` 중 예외가 발생해 `StopAssetEditing()`이 누락될 위험이 있었고, 스크립트 컴파일 도중 임포트를 실행하면 생성된 `GmBehaviour` 타입을 찾지 못해 프리팹 컴포넌트 부착이 실패할 수 있었습니다.
- **해결**: `EditorApplication.isCompiling` 진입 가드를 추가하고, `AssetDatabase.Refresh(ImportAssetOptions.ForceSynchronousImport)` 선행 호출 후 `ImportSprites`를 `try/finally`로 감싼 **2패스 구조**(`StartAssetEditing`/`StopAssetEditing` → 동기 `Refresh()` → `LoadAssetAtPath<Sprite>()`)로 개편했습니다.

### ⑤ 정적 코드 리뷰로 확인한 외부 GMS2 메타데이터 경로 안전성
- **문제**: `.yyp` 최상위 리소스 경로에는 `IsPathInsideRoot` 검사를 두었지만, 스프라이트 프레임(`frameId`), 충돌 이벤트 파일명, 인스턴스 생성 코드 파일명과 `UnityPackageExporter`의 출력 경로에는 동일한 root containment 검사가 빠져 있었습니다. 조작된 GMS2 프로젝트를 열거나 내보낼 때 프로젝트/번들 루트 밖 파일에 접근하거나 덮어쓸 수 있는 경로입니다.
- **대응 계획**: 모든 입력/출력 경로에 `Path.GetFullPath` 기반 root containment와 단일 파일명 검증을 일관 적용하고, export는 임시 staging 디렉터리 생성 후 검증·이동하는 구조로 전환할 예정입니다.

---

## 5. 품질 검증 현황 (2026-12-21 기준)

Phase 2 고도화(`4e26a61`) 완료 시점에 로컬 `.NET 8` 환경에서 빌드, 단위 테스트, CLI 드라이런을 직접 실행해 통과를 확인했습니다.

- **솔루션 빌드**: `dotnet build GmToUnity.sln` → **경고 0 / 오류 0**
- **xUnit 단위·통합 테스트**: `dotnet test` → **46 / 46 전체 통과** (베이스라인 30개 → 46개)
  - `CoordinateConverterTests.cs`: `Y-Down → Y-Up`, 피벗 반전, BBox → `BoxCollider2D` PPU 변환 및 경계값 검증
  - `GmsProjectLoaderTests.cs`: GMS `1.x`/`2.0` 파싱, 타일·배경·에셋·중첩 폴더 레이어, 멀티 프레임·BBox, `null`/손상 `.yy` 방어
  - `LlmTranspilerClientsTests.cs`: Gemini / OpenAI-Compatible 클라이언트 요청·HTTP 오류 처리
  - `StructuredTranspileParserTests.cs`: Structured Output JSON 파싱 및 코드 펜스 폴백
  - `RoslynCSharpValidatorTests.cs`: 구문·시맨틱 오류 진단, 크로스 파일 상속, 프롬프트 명시 전체 Runtime API 컴파일 검증
  - `SelfHealingTranspilationPipelineTests.cs`: Roslyn 오류 피드백 기반 자동 재시도(Self-Healing) 루프 검증
  - `MockTranspilerAndRoomBootstrapTests.cs`: Mock 드라이런 및 Room/Instance Creation Code 부트스트래퍼 생성·내보내기
  - `UnityPackageExporterTests.cs`: 단일 출력 패키지 구조, 스텁 생성 옵션, `project_ir.json` camelCase 키 검증
  - `UnityEditorBridgeSyntaxTests.cs`: Unity 2022.3 LTS / Unity 6 C# 9 엄격 모드 전체 시맨틱 컴파일, DTO 키 정합성, 2패스 임포트·컴파일 가드 검증
- **CLI 드라이런**: `SampleGms2Game.yyp --dry-run --export-unity` → **5 / 5 Roslyn 검증 통과 (시도 1회, 스텁 0개)**

---

## 6. 앞으로의 로드맵

[TODO.md](https://github.com/dlrmsah0603-rgb/GmToUnity/blob/develop/TODO.md)와 Notion 정적 코드 리뷰 우선순위를 기준으로 다음 단계를 진행할 예정입니다.

- [ ] **경로 안전성 및 신뢰 경계 보강 (P1)**: 모든 GMS2 메타데이터 기반 입력·출력 경로에 `Path.GetFullPath` root containment 검사 적용, 임시 staging export 전환, 악성 경로/symlink 회귀 테스트 추가
- [ ] **실환경 E2E 통합 검증**: 실제 Unity 2022.3 LTS / Unity 6 에디터에서 번들 실임포트 확인, 실제 Gemini / 로컬 Ollama(`qwen2.5-coder` 등) 연동 Self-Healing 성공률 측정, Avalonia 데스크톱 GUI 수동 UI/UX 점검
- [ ] **미지원 리소스 및 Unity 씬 생성 확장**: `Sound` 오디오 복사 및 `AudioClip` 매핑, 파싱 완료된 `GMRTileLayer` → Unity `Grid`+`Tilemap` 및 `GMRBackgroundLayer` 씬 배경 생성, 다중 프레임 스프라이트 `.anim`/`AnimatorController` 자동 생성
- [ ] **트랜스파일러·Desktop 편의 기능**: `.gml` 해시 기반 증분 변환 캐시, Desktop 설정 영속화, 로컬 Unity `Managed` DLL 연동 통합 테스트, `GmRuntime` GML API 커버리지 추가 확장
- [ ] **CI/CD 자동화**: `.github/workflows`에 Push/PR `dotnet build` · `dotnet test` 품질 게이트 및 OS별 `dotnet publish` 패키징 스크립트 추가

---

### 마치며

"GMS2 프로젝트의 정형 구조는 파서가 정확하게 잡고, GML 로직은 LLM과 Roslyn 컴파일러가 협업해 고친다"는 아이디어에서 출발해 파서, IR, Self-Healing 파이프라인, Avalonia 데스크톱 앱, Unity 자동 임포터까지 하나의 흐름으로 엮어낸 과정이었습니다. 기능 구현 못지않게 **Mock 드라이런으로 프롬프트-런타임 불일치를 조기에 잡아낸 경험, Unity 2022.3/6 시맨틱 컴파일 테스트로 숨은 누락을 찾아낸 과정, 그리고 정적 코드 리뷰로 외부 입력 경로의 보안 경계를 점검한 일**이 도구의 완성도를 끌어올리는 데 가장 큰 밑거름이 되었습니다.
