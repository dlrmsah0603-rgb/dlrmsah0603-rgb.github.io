---
title: 죽어도 결석은 안돼! 복구 개발기 (v1.0 코드 감사 & 버그 수정)
date: 2026-12-22 19:00:00 +0900
categories: [Projects, DontBeAbsent]
tags: [unity, csharp, urp, 2d, game, debugging, refactoring]
---

# [죽어도 결석은 안돼!] 1년 전 조별과제 Unity 게임을 다시 꺼내다 — 정적 코드 감사부터 P0~P2 복구·실플레이 회귀 대응까지

> **Repository**: [dlrmsah0603-rgb/Dont-be-absent-](https://github.com/dlrmsah0603-rgb/Dont-be-absent-)  
> **Origin Mirror**: [dlrmsah0603-rgb/sw_team3](https://github.com/dlrmsah0603-rgb/sw_team3) (2025년 세종대학교 조별과제 `v1.0` / `4645a8a`)  
> **작업 기간**: 2026.12.22 (진행 중, `develop` 브랜치 `95183af` → `05d16f7`)  
> **기술 스택**: Unity 2D (URP), C#, TextMeshPro, ScriptableObject, Animator, PlayerPrefs(JSON 직렬화)

---

## 1. 프로젝트 소개 및 리팩토링 배경

《**죽어도 결석은 안돼! (Don't be absent!)**》는 2025년 조별과제로 제작한 Unity 2D 횡스크롤 디펜스·패링 액션 게임입니다. 플레이어는 아군 유닛을 소환해 전선을 유지하면서, 강화 적·보스의 공격을 패링(`Space`)해 게이지를 모으고, BSP 트리 기반 스킬트리(`Tab`)에서 획득한 패시브·액티브 스킬(`Q`/`W`/`E`)을 활용해 총 5개 스테이지를 돌파합니다.

최종 발표 버전(`v1.0`, 머지 커밋 `4645a8a`) 이후 저장소가 1년간 그대로 멈춰 있었지만, 원본 팀 작업 기록은 보존한 채 **2026-12-22** 기준으로 개인 저장소(`Dont-be-absent-`)로 미러링해 분리했습니다. 목표는 무작정 새 기능을 덧붙이기보다, **먼저 실제 플레이 가능한 완성 상태를 복구하고 버그와 UI/UX를 단계적으로 개선**하는 것이었습니다.

시작에 앞서 **게임 C# 스크립트 75개, Unity 씬·프리팹·애니메이터·ScriptableObject, 그리고 Git 병합 이력 전체**를 교차 검사했습니다. 코드를 단독으로 읽지 않고 YAML 에셋(`m_Script`, `m_TagString`, `m_IsActive`, `m_Enabled`, Animator 트리거)까지 함께 추적한 덕분에, 코드만 봐서는 절대 안 보이던 병합 유실과 미연결 버그가 한꺼번에 드러났습니다.

---

## 2. 코드 감사 결과 요약 (게임 구조 & 발견된 결함)

프로젝트는 싱글톤 매니저와 씬/프리팹/ScriptableObject가 강하게 맞물려 돌아가는 구조입니다.

```text
[ MainMenuScene (영속 싱글톤) ]
  ├─ ProgramStarter (DontDestroyOnLoad, PlayerPrefs JSON 세이브: UnlockedStage, Gem, UnitStat, 통계)
  └─ SoundManager   (DontDestroyOnLoad, 씬별 BGM 제어)
        ▼
[ StageSelectScene / DNALabScene / StoryScene / CreditScene ]
  ├─ StageManager / MoveScene (스테이지 해금·전환)
  ├─ CharacterSelectionUI     (DNA Lab: 젬 소비 유닛 레벨업, 최대 Lv.5)
  ├─ StoryManager             (스테이지 전후 스토리 이미지 시퀀스)
  └─ CreditScroller           (누적 사망/패링 성공·실패 통계 출력)
        ▼
[ GameStageScene / TutorialScene ]
  ├─ GameManager + GaugeManager + BSP/GradientAnimator (패링 게이지·스킬트리·Q/W/E 액티브 스킬)
  ├─ PlayerStats / PlayerMovement / PlayerParry / PlayerAttack
  ├─ UnitStats / AutoWalk + AllySpawner (아군 유닛·타워·일반 적)
  └─ EnemySpawner + StrongEnemyAI + 보스 5종 / 강화 적 3종 패턴 스크립트
```

정적 감사에서 드러난 핵심 문제는 단순 오타가 아니라, **최종 발표 직전 머지 충돌 해결 과정에서 양쪽 브랜치의 작업물이 서로 덮어씌워졌고, 구현된 기능 중 상당수가 실제 게임 구동에 연결되어 있지 않다는 사실**이었습니다.

| 우선순위 | 영역 | 감사에서 발견된 핵심 결함 |
| :--- | :--- | :--- |
| **P0 (Critical)** | 빌드 / 승패 / 스킬 | • `PauseManager.cs`, `QuitGame.cs`의 `using UnityEditor;` 미가드 (Standalone 빌드 실패)<br>• `GameStageScene` 아군 타워(`tower_ally`)의 `IsTower = 0` (파괴돼도 게임 오버 미발생)<br>• `GameManager.Enqueue()` 참조형 `SkillData` 정방향 복사 (4번째 스킬 획득 시 3슬롯 동일 스킬로 덮어쓰기)<br>• 공격 스킬 4종의 `StrongEnemyAI` null 미체크(일반 적 NRE/0딜) 및 `Crimson_Cataclysm` 이중 `foreach`(중첩 딜) |
| **P1 (High)** | 보스전 / 저장 / 성능 | • Stage 1(`KingSkeleton`)·Stage 4(`NightBorne`) 보스 및 Collider2D 태그가 `Untagged` (스킬 4종 판정 제외)<br>• 보스 드랍 젬을 추가로 줍지 않으면 스테이지 중 획득 젬 미저장 / Stage 1 반복 클리어로 전체 스테이지 해금 가능<br>• Betrayer 유성우 역발사, Bringer `while(true)` 무한루프, 보스 3종 `Random.Range` 상한 제외로 패턴 미도달, NightBorne 은신 대상 오류, EvilWizard `Die`/`die` 불일치, Werewolf 도약 무시, Gorgon 독 투사체 정지<br>• `GradientAnimator` + `MaterialInstanceUtility`의 `Update()` 내 반복 `new Material()` 생성 누수<br>• `CalcDamage` 곱셈 0 문제, `IRPhase` 초기 DEF 0 무효, 일반 적 공격 방어력 미적용 |
| **P2 (Medium)** | 전투 / UI / 연출 | • `BSP` 리프 노드 클릭 시 NRE, `UIHoverSpawner` 노드 간 이동 시 툴팁 미갱신, `SkillTreeButtonEvent` 중복 부착 및 `Time.timeScale` 충돌<br>• 패링 시 관성 미끄러짐, 반격 방향 미반전·이중 피격, 히트스톱 중 사망 시 영구 정지 위험, `isStunned` 미정지, `CameraShake` 충돌<br>• `EnemySpawner` `InvokeRepeating` 고정 주기로 스폰 가속 미반영<br>• Mage 사과 데미지 미전달, `FlyingEye` 부모 누수·젬 미연결, `CreditScene` `creditText` 미연결(`{0}/{1}/{2}` 원문 노출) |
| **P3 (Low)** | 유실 기능 / 정리 | • `4645a8a` 머지에서 사라진 `EmptyCanvas`(패링 콤보 숫자 팝업) 및 `PlayerParryAniamaion`(`doParry`)<br>• 프리팹에서 빠진 `MushroomUnitAttack.cs`, `if (false)`로 꺼진 `PlayerAttack`, 호출처 없는 `SavePlayerData()` 등 (기획 결정 후 복원/제거 예정) |

---

## 3. 타임라인으로 보는 복구 여정 (2026.12.22)

한꺼번에 30개 가까운 항목을 고치지 않고, **기준 커밋(`develop` @ `95183af`)을 고정한 뒤 Phase 단위로 수정 → 점검 → 한국어 커밋 → 원격 푸쉬** 원칙으로 진행했습니다. 동시에 Notion `Projects` 하위 프로젝트 페이지(`죽어도 결석은 안돼!`)와 로컬 `ROADMAP.md`·Notion `로드맵` 문서를 동기화하며 진행 상황을 관리했습니다.

### Phase 0 (P0). 빌드 가능 상태 확보 & 크래시/승패 조건 복구 — `dbee38f`
- `PauseManager.cs`, `QuitGame.cs`에서 불필요한 `using UnityEditor;`를 제거했습니다.
- `GameStageScene.unity`의 `tower_ally` `UnitStats.IsTower`를 `0` → `1`로 복구했습니다.
- `GameManager.Enqueue()`의 정방향 참조 복사를 역방향 시프트 + 새 `SkillData` 인스턴스 할당으로 수정했습니다.
- `GameManager.ExecuteSkill()`과 `AmmoCycle.cs`에 `StrongEnemyAI` null 체크 및 일반 적(`UnitStats`) 피격 처리를 추가하고, `Crimson_Cataclysm`의 이중 `foreach`를 제거했습니다.

### Phase 1 (P1). 보스전 · 저장/해금 · Material 누수 · 전투 공식 수정 — `c6956d5`
- **보스 태그 & 저장/해금**: `KingSkeleton.prefab`, `NightBornePrefab.prefab` 태그를 `Enemy`로 지정했습니다. `GameManager.SaveGems()`를 추가해 보스 처치 시점과 `StoryScene` 전환 직전 누적 젬을 자동 저장하도록 보강했고, `StoryManager`가 `MoveScene.currentStage` 기준으로 스토리를 재생하며 `playingStoryIndex == unlockedStage`일 때만 다음 스테이지를 해금하도록 고쳤습니다.
- **보스 5종 & 강화 적 2종 패턴**:
  - `Betrayer`: `ChargeProjectile`의 `-1.0f` 방향 반전 제거, 프리팹 에셋 원점 대신 런타임 `bossTR` 좌표 기준 발사, 유성우 채널링 대기(`0.5s`) 추가
  - `Bringer of Death`: `while (true)` 제거, `Random.Range(1, 5)`로 소환 패턴(`case 4`) 활성화, 회전 스펠 중심 좌표 매 루프 갱신
  - `King Skeleton` / `NightBorne`: `Random.Range(0, 3)`으로 근접 3단 콤보(`case 0`)·천둥 벼락(`case 2`) 도달 가능화, `NightBorne`은 매니저가 아닌 `bossTR`의 Renderer/Collider를 토글하고 낙하 시 반드시 복구(`true`), `LightningProjectile`은 `Player`/`Ally` 레이어 기준으로 충돌 정리
  - `Evil Wizard`: Animator 파라미터 `Die` → `die` 통일, `Shockwave` `Space.World` 이동 + `speed: 10` 통일, `playerTR` null 가드
  - `Werewolf` / `Gorgon`: `StrongEnemyAI.isPhysicsControlledByPattern` 플래그로 도약 중 `Dynamic` 전환 보장, `PoisonProjectile`에 이동 로직(`linearVelocity`/`Update` 폴백) 추가
- **성능 & 전투 공식**: `MaterialInstanceUtility`와 `GradientAnimator`, `AutoSelector`에서 Material 인스턴스를 1회 생성·재사용하고 `OnDestroy()`에서 해제하도록 바꿨습니다. 또한 `CalcDamage`의 `atk`와 `parryComboCount` 곱셈을 분리하고, `IRPhase`는 가산 방어력(`GetEffectiveDef()`)으로 변경해 `PlayerStats.TakeDamage()`에 일괄 적용했습니다.

### Phase 2 (P2). 스킬트리 · 패링/카메라 · 스폰 가속 · DNA Lab · 크레딧/튜토리얼 — `65bd218`
- **스킬트리·시간제어**: `BSP.SearchAndCheckVisit()` 리프 노드 null 가드, `UIHoverSpawner` 노드 간 직접 이동 시 툴팁 갱신, `SkillTreeButtonEvent.IsSkillTreeOpen`과 `PauseManager.IsPaused` 정적 상태로 `Time.timeScale` 제어 일원화.
- **패링·히트스톱·스턴·카메라**: 패링 시 수평 속도 `0` 고정, `PerformAttack()` 내 `SetAttackDirection()` 호출 및 이중 피격 정리, `StrongEnemyAI`의 `isStunned` 실제 정지·방어력 클램프·히트스톱 중 사망/`OnDestroy` 시 `Time.timeScale` 안전 복구, `CameraShake`의 `Time.unscaledDeltaTime` 및 `ShakeOffset` 합성.
- **스폰 가속·DNA Lab·유닛·크레딧**: `EnemySpawner.AdjustSpawnIntervals()` 추가로 타워 HP 2/3 이하/90초 경과 시 실제 스폰 간격 재등록, Mage 사과에 `attackDamage` 전달 및 Mage/Healer 애니메이션 트리거 복원, DNA Lab 5레벨 경고 문구 분리, `FlyingEye` `gemPrefab` 연결 및 부모 누수 제거, `AmmoCycle` 수명(5초)·좌우 방향 반영, `CreditScene` `creditText` 연결.

### 실플레이 테스트 핫픽스 (튜토리얼 · 초기화) — `05d16f7`
정적 수정 직후 Unity 에디터에서 직접 돌려보며 즉시 드러난 회귀 버그 3건을 잡아 분리 커밋했습니다.

---

## 4. 개발 중 마주한 핵심 트러블슈팅 & 설계 회고

### ① `4645a8a` 최종 발표 머지가 남긴 양방향 유실
- **문제**: Git 이력을 대조해 보니 `c0badbf`와 `6878f3b`가 합쳐진 `4645a8a`에서 `walking_red_left.controller`는 `UI_branch` 쪽을 택하면서 `doParry`/`PlayerParryAniamaion`이 사라졌고, 반대로 `GameStageScene.unity`는 `c0badbf` 쪽을 택하면서 `EmptyCanvas`와 `BloodCata` 세팅이 유실되어 있었습니다.
- **회고**: Unity YAML(씬·애니메이터) 충돌을 통째로 한쪽 브랜치로 덮어 해결하면 코드에는 남아 있는데 실제 씬/컨트롤러에서는 끊어지는 조용한 회귀가 생깁니다. Phase 3에서 각 유실 기능의 복원 여부를 기획 관점에서 다시 결정할 예정입니다.

### ② 중복 컴포넌트 정리하다 `Tab` 스킬트리를 통째로 꺼버린 실수
- **문제**: P2(`65bd218`)에서 `SkillTreeButtonEvent`가 `BSPSystem`과 `SkillTreeButton` 두 곳에 중복 부착된 것을 보고 `BSPSystem` 쪽을 껐더니, 튜토리얼과 본 게임 모두 `Tab`을 눌러도 스킬트리가 전혀 열리지 않았습니다.
- **원인**: 씬 계층의 `m_IsActive`까지 끝까지 확인하지 않았던 게 원인이었습니다. `TutorialScene`과 `GameStageScene` 모두 **`SkillTreeButton` 오브젝트 자체가 `m_IsActive: 0`(비활성)**이었고, 실제로 동작하던 건 활성 오브젝트인 `BSPSystem` 쪽이었습니다.
- **해결**: 두 씬 모두 `BSPSystem`의 `SkillTreeButtonEvent`를 다시 켜고(`m_Enabled: 1`), 비활성인 `SkillTreeButton` 쪽을 비활성화해 복구했습니다(`05d16f7`).

### ③ 튜토리얼 적 `myData` 제거 후 숨어 있던 `attackDamage: 50` 노출
- **문제**: DNA Lab에서 아군 Soldier를 강화하면 튜토리얼 적까지 강해지는 걸 막으려고 `Enemy Prefab.prefab`의 `myData: soldier.asset`을 비웠더니, 아군 소환 튜토리얼의 러브샷(동시 사망) 구도가 깨졌습니다.
- **원인**: Git 이력(`05d1a21`)을 추적해 보니, 원래 `10 HP / 1 dmg`였던 튜토리얼 적이 `150 HP / 50 dmg + myData: soldier.asset`으로 덮여 있었고, `myData`가 `attackDamage`를 `20`으로 눌러 준 덕분에 Lv.1 아군 Soldier(`150 HP / 20 dmg`)와 러브샷이 나고 있었습니다. `myData`를 떼자 프리팹의 원시 값 `50`이 그대로 노출된 것입니다.
- **해결**: `myData: {fileID: 0}`(DNA Lab 강화 영향 차단)은 유지하되 프리팹 수치를 `maxHealth: 150`, `attackDamage: 20`으로 맞춰 원래의 러브샷 밸런스를 복구했습니다(`05d16f7`).

### ④ 게임 시작 직후 해골 병사 한 대에 아군 타워가 원콤 남
- **문제**: 게임 시작 직후 상대 해골 병사(50 데미지)가 아군 타워(2000 HP)를 한 대 때리자 즉시 파괴되었습니다.
- **원인**: `UnitStats.Start()`와 `AutoWalk.Start()`가 `currentHealth = maxHealth;`보다 먼저 `ProgramStarter.Instance.GetUnitsData()`를 null 체크 없이 호출하고 있었습니다. `MainMenuScene`을 거치지 않고 에디터에서 씬을 단독 Play하면 `ProgramStarter.Instance == null`로 예외가 나고, 씬에 저장된 `currentHealth: 0` 상태로 시작해 아무 공격 1대만 맞아도 즉시 파괴된 것입니다. 같은 원인으로 `GameManager.Awake()` 74행에서도 `NullReferenceException`이 발생했습니다.
- **해결**: `UnitStats.cs`, `AutoWalk.cs`에서 `myData != null && ProgramStarter.Instance != null`일 때만 `GetUnitsData()`를 호출하도록 가드하고, `GameManager.Awake()` 74행도 `PlayerPrefs.GetInt("UnlockedStage", 1)`로 폴백하도록 수정했습니다(`05d16f7`).

### ⑤ 정적 분석으로 얻은 가장 큰 교훈
- **의도적으로 비활성화·조정한 값과 진짜 버그를 섞어 수정하면 안 된다.** 주석 처리된 패턴, 비활성 오브젝트, 프리팹에 남아 있는 원시 수치에는 당시 팀원들이 테스트하며 맞춰 둔 밸런스 맥락이 숨어 있습니다.
- 앞으로는 크래시·빌드 오류 외에 밸런스나 패턴 활성화에 영향을 주는 변경은 반드시 먼저 검토하고, 정적 분석은 가설로 두고 실제 Unity 실행으로 검증하는 순서를 지키기로 했습니다.

---

## 5. 현재까지의 검증 현황 (2026-12-22 기준)

- **정적 점검**:
  - P1 수정 C# 21개 파일 괄호/시그니처 균형 점검 통과
  - P2 수정 C# 19개 파일 괄호/시그니처 균형 점검 통과
- **실플레이 확인 완료 (Unity 에디터)**:
  - `UnitStats` / `AutoWalk` 가드 적용 후 아군 타워 원콤 버그 해결 확인
  - `GameManager.Awake()` 74행 `ProgramStarter` null 가드 적용 완료
- **커밋 이력 (`develop`)**:
  - `dbee38f` — `fix(p0): 빌드 오류·아군 타워·스킬 슬롯 및 일반 적 피격 버그 수정`
  - `c6956d5` — `fix(p1): 보스·강화몹 패턴, 젬 저장, 스테이지 해금, Material 누수 및 전투 공식 수정`
  - `65bd218` — `fix(p2): 스킬트리·패링/카메라·스폰 가속·DNA Lab·크레딧·튜토리얼 안정화`
  - `abececb` — `update readme`
  - `05d16f7` — `fix(tutorial,init): 튜토리얼 탭/밸런스 복구 및 ProgramStarter null 가드 추가`
- **아직 미검증 항목**: Windows Standalone 빌드 통과 여부 및 Stage 1~5 / 튜토리얼 / 엔딩 크레딧 전체 회귀 테스트

---

## 6. 앞으로의 로드맵

- [ ] **에디터 변경분 정리 및 원격 동기화**
  - Unity 에디터가 건드린 `ProjectVersion.txt`, `manifest.json`, `packages-lock.json`, `UniversalRenderPipelineGlobalSettings.asset`, `ShaderGraphSettings.asset`, `PackageManager.policy` 분리 확인
  - `05d16f7` 커밋을 `origin/develop`에 푸쉬
- [ ] **P1·P2 밸런스 영향 항목 재검토**
  - 보스 미사용 패턴 활성화(`KingSkeleton` `case 0`, `Bringer` `case 4`, `NightBorne` `case 2`), 적 스폰 가속 실제 반영, 패링 반격 이중 피격 제거, 스킬/방어력 수치 조정, Mage 사과 데미지 연동을 유지할지 되돌릴지 실플레이로 확정
- [ ] **전체 회귀 테스트 & Standalone 빌드 검증**
  - Windows Standalone 빌드 성공 확인 및 튜토리얼 → Stage 1~5 → DNA Lab → 엔딩 크레딧 완주 점검
- [ ] **Phase 3 (P3): 유실 기능 복원 여부 결정 & 프로젝트 정리**
  - 패링 콤보 숫자 팝업(`ComboDigits` + `EmptyCanvas`), 플레이어 패링 애니메이션(`PlayerParryAniamaion`), 버섯 광역 포자 공격(`MushroomUnitAttack.cs`), 플레이어 스탯 영구 저장(`SavePlayerData`), 일반/점프 공격(`PlayerAttack.cs`) 방향 확정
  - 미사용 스크립트(`TowerStats.cs`, `UIManager.cs` 등) 및 구버전/백업 씬 정리

---

### 마치며

1년 전 조별과제로 마무리했던 Unity 게임을 다시 열어 C# 스크립트 75개와 씬·프리팹·Git 이력을 한 번에 훑어본 작업은, 단순한 버그 픽스 이상으로 **"당시 마감 직전 병합 과정에서 무엇이 끊어졌는가"**를 정확히 복기하는 과정이었습니다. 정적 분석 덕분에 빌드 실패, 스킬 슬롯 참조 복사, 보스 패턴 누락, Material 누수 같은 굵직한 결함을 빠르게 찾아낼 수 있었지만, 동시에 **실제 에디터에서 한 번만 눌러 봐도 드러나는 비활성 오브젝트(`SkillTreeButton`)나 프리팹 원시 수치(`attackDamage: 50`)** 앞에서 정적 분석의 한계도 분명하게 배웠습니다.
