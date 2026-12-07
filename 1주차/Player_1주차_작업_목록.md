# Player 파트(Part 2) 1주차 작업 목록

작성일: 2026-12-07 (월) · 담당: Part 2 Player · 기간: 12/07 (월) ~ 12/11 (금)

이번 주 목표는 Notion 개발 일정의 **"[Player] 캐릭터 이동·입력" (1주, v0.1)** 이다.

기준:

- Notion "팀 프로젝트 공유문" (2026-12-07 13:53 수정본): 개발 일정 캘린더, System Spec, 코어 시스템 규칙, 데이터 에셋 명세, 프로젝트 기본 구조
- `BossRush` 레포 `Develop` 브랜치 `89dbbd4` (Core의 `Types/`, `Interfaces/`, `Core/`, `Rush/` 반영됨)

**확인하지 못한 것**: 캘린더 아래에 링크된 "파트별 주간 개발 목표" 문서는 접근 권한이 없어 읽지 못했다. 자세한 항목과 완료 기준이 그 문서에 있다고 적혀 있으므로, 5절의 완료 기준은 내가 잡은 안이다. 문서를 직접 열어 맞춰 봐야 한다.

## 1. Notion에서 바뀐 것

| 항목 | 이전 (`Player_파트_작업_일정.md`) | 지금 |
|---|---|---|
| 전체 기간 | 12/07 ~ 04/30 (가정) | **12/07 ~ 02/26, 12주 (확정)** |
| 1주차 | 0단계 준비 (에셋 선정, 설계) | **캐릭터 이동·입력 구현** |
| v0.1 판정 | 01/29 | **5주차 (01/04 주)** |
| 다른 파트와 규격 확정 | 대면 회의에서 | **2주차 (12/14 주)** |
| Core 코드 | Develop에 없음 | Develop에 있음 |

Player 파트의 12주 일정은 다음과 같다.

| 주 | 시작일 | 항목 | 버전 |
|---|---|---|---|
| **1** | **12/07** | **캐릭터 이동·입력** | v0.1 |
| 2 | 12/14 | 숄더뷰 카메라·조준 (◆ 규격 확정) | v0.1 |
| 3 | 12/21 | 사격 자세·애니메이션 | v0.1 |
| 4 | 12/28 | 질주·소생 동작 | v0.1 |
| 5 | 01/04 | 통합·버그 수정 (◆ v0.1 판정) | v0.1 |
| 6 | 01/11 | 보조무기 전환 | v0.2 |
| 7 | 01/18 | 장착 무기 반영 | v0.2 |
| 8 | 01/25 | 회복 키트 사용 | v0.2 |
| 9 | 02/01 | 버그 수정 (◆ v0.2 판정) | v0.2 |
| 10 | 02/08 | 추가 전투 기능 (기획 후, 설 연휴) | v0.3 |
| 11 | 02/15 | 연출·사운드 | v0.3 |
| 12 | 02/22 | 버그 수정 (◆ 최종 빌드) | 최종 |

같은 주에 다른 파트는 Core "러시 단계 전환·준비 체크", Combat "무기 데이터·액터 뼈대", Loot "아이템·능력치 규격 초안", UI/Level "테스트 아레나, HUD 구조"를 한다. 이번 주에는 다른 파트의 결과물을 기다릴 일이 없다.

## 2. Develop에서 확인한 Core 상태

기존 설계 문서가 가정으로 둔 것을 실제 코드와 맞춰 봤다.

| 항목 | 실제 상태 | 이번 주 영향 |
|---|---|---|
| `AHBCharacterBase` | `ACharacter` + `IHBDamageable`. `UHBHealthComponent`를 소유한다. 생성자는 **기본 생성자뿐** | `FObjectInitializer` 생성자가 없어 이동 컴포넌트를 교체할 수 없다 (3절 A-1) |
| `UHBHealthComponent` | `SetHealth(Current, Max)` 구현됨. `ApplyDamage`는 TODO | 서버에서 `MaxHP` 초기화 가능 |
| 상태 태그 | `Types/HBGameplayTags.h`에 `State_Player_Downed/Reviving/Sprinting/Aiming`이 이미 있다 | `HBPlayerTags.h/.cpp`는 만들지 않는다 |
| `AHBPlayerState` | `LifeState`, `OnLifeStateChanged` 있음 | 4주차에 쓴다 |
| `AHBPlayerController` | `RequestInteract`, `SetReady` 있음. 서버 쪽은 TODO | 5주차 전까지 영향 없음 |
| GameMode | `GlobalDefaultGameMode`는 C++ `HBGameMode`. `DefaultPawnClass`는 비어 있고 `BP_HBGameMode`는 아직 없다 | 캐릭터를 스폰시킬 방법이 필요하다 (3절 A-2) |
| 입력 에셋 | 템플릿의 `Content/ThirdPerson/Input/`에 `IMC_Default`, `IA_Move`, `IA_Look`, `IA_Jump`만 있다 | 위치를 정해야 한다 (3절 A-3) |
| `Content/Player/`, `Content/Data/Player/`, `Content/Maps/Test/` | `.gitkeep`만 있다 | 이번 주에 채운다 |
| `Build.cs` | `EnhancedInput`, `GameplayTags`, `NetCore` 포함 | 수정 요청할 것 없음 |
| 소스 인코딩 | `.editorconfig`: `charset = utf-8`, CRLF, 탭 | 이대로 저장한다 |

## 3. 작업 목록

### A. 월요일에 Core에 요청할 것

코드를 쓰기 전에 보내 둔다. 답을 기다리는 동안 B부터 진행한다.

- [ ] **A-1. `AHBCharacterBase`에 `FObjectInitializer` 생성자 추가 요청.** 질주·조준 속도를 이동 예측에 실으려면 `UHBPlayerMovementComponent`로 교체해야 하고, 그러려면 부모가 `ObjectInitializer`를 넘겨받아야 한다. 이번 주 범위(걷기·점프)에는 없어도 되지만, 2주차 조준 속도와 4주차 질주에서 필요하다.
- [ ] **A-2. `BP_HBGameMode`를 누가 만드는지 확인.** `HBGameMode.cpp` 주석은 "DefaultPawnClass는 BP_HBGameMode에서 지정한다"인데 에셋이 없다. 정해질 때까지는 D-5의 테스트용 GameMode로 진행한다.
- [ ] **A-3. 입력 에셋 위치 확인.** 템플릿 것을 `Content/Player/Input/`으로 옮길지, 새로 만들지. `Content/ThirdPerson/`은 Player 폴더가 아니라서 임의로 옮기지 않는다. 답이 없으면 D-1대로 새로 만든다.

### B. 브랜치

- [ ] **B-1.** `git switch -c feature/Player/movement-input origin/Develop`
- [ ] **B-2.** 첫 push는 `git push -u origin feature/Player/movement-input`. 이렇게 하지 않으면 업스트림이 Develop으로 잡혀 Develop에 바로 올라간다.

### C. C++ (`Source/BossRush/Player/`)

코드 초안은 `Player_클래스_구성_코드.md`에 있다. 그대로 붙이지 말고 아래 "초안에서 고칠 것"을 반영한다.

- [ ] **C-1. `UHBPlayerStatsDataAsset`** (`UPrimaryDataAsset`). 데이터 명세 2.1의 필드를 전부 넣는다. 이번 주에 쓰는 값은 `MaxHP`, `WalkSpeed`, `HipArmLength`, `HipSocketOffset`, `HipFOV`뿐이지만, 에셋을 다시 만들지 않도록 필드는 지금 다 둔다. (초안 5.1)
- [ ] **C-2. `UHBPlayerInputConfig`** (`UDataAsset`). `DefaultMappingContext`와 `IA_*` 참조. 이번 주에 값을 채우는 것은 Move, Look, Jump다. (초안 5.2)
- [ ] **C-3. `AHBPlayerCharacter`** (`AHBCharacterBase` 상속) 뼈대.
  - 스프링암 + 카메라를 붙이고 Hip 값(300, (0, 60, 20), FOV 90)을 `PlayerStats`에서 읽어 넣는다. 보간, 조준 전환, 벽 충돌 조정은 2주차 일이다.
  - `BeginPlay`에서 `MaxWalkSpeed = PlayerStats->WalkSpeed`. 서버와 클라이언트가 같은 에셋을 읽으므로 양쪽 다 실행한다.
  - 서버 `BeginPlay`에서 `HealthComponent->SetHealth(MaxHP, MaxHP)`.
  - `bOrientRotationToMovement = true`, `bUseControllerRotationYaw = false` (평상시 설정).
- [ ] **C-4. 입력 바인딩.** `PawnClientRestart()`에서 `IMC_Default` 등록, `SetupPlayerInputComponent()`에서 Move, Look, Jump 바인딩. `AHBPlayerController`는 Core 소유라 고치지 않는다.
- [ ] **C-5. 빌드 확인.** 에디터를 닫고 빌드한 뒤 연다.

**초안에서 고칠 것**

| 초안 | 고칠 내용 |
|---|---|
| `Player/HBPlayerTags.h/.cpp` | 만들지 않는다. `Types/HBGameplayTags.h`의 `HBGameplayTags::State_Player_*`를 쓴다 |
| `AHBPlayerCharacter(const FObjectInitializer&)` + 이동 컴포넌트 교체 | A-1이 반영되기 전에는 기본 생성자로 만들고 기본 `CharacterMovementComponent`를 쓴다 |
| `UHBPlayerMovementComponent`, `UHBPlayerCameraComponent`, `UHBPlayerAnimInstance` | 이번 주에는 만들지 않는다 (2 ~ 4주차) |
| `IHBAimProvider`, `IHBWeaponHandler` 구현 | 이번 주에는 넣지 않는다. 2주차 규격 확정 때 Combat과 정한다 |
| Sprint, Aim, Fire, Reload, Interact 핸들러 | 이번 주에는 넣지 않는다 |

### D. 에디터 작업

- [ ] **D-1. 입력 에셋** (`Content/Player/Input/`): `IA_Move` (Axis2D), `IA_Look` (Axis2D), `IA_Jump` (Bool), `IMC_Default`. A-3 답이 없으면 템플릿 것을 복제해서 만든다. 템플릿 원본과 이름이 같으므로 `DA_PlayerInput`에서 `Content/Player/Input/` 쪽을 골랐는지 확인한다.
- [ ] **D-2. `DA_Player_Default`** (`Content/Data/Player/`): 데이터 명세 2.1의 초기값 그대로.
- [ ] **D-3. `DA_PlayerInput`** (`Content/Data/Player/`): D-1의 에셋 연결.
- [ ] **D-4. `BP_HBPlayerCharacter`** (`Content/Player/`): 메시 `SKM_Manny`, 애님 BP는 템플릿의 `ABP_Manny`를 임시로 쓴다. `PlayerStats`, `InputConfig` 지정. 블루프린트에는 로직을 넣지 않는다.
- [ ] **D-5. 테스트 맵 `L_Test_Player`** (`Content/Maps/Test/`): 바닥, 계단·경사, 점프할 턱, PlayerStart 2개 이상. `AHBGameMode`를 부모로 하는 테스트용 GameMode 블루프린트(`Content/Player/BP_HBGameMode_PlayerTest`)를 만들어 `DefaultPawnClass`를 지정하고, 맵의 World Settings에서 GameMode Override로 건다. `DefaultEngine.ini`와 공용 맵은 건드리지 않는다.

### E. 멀티플레이 확인

- [ ] **E-1.** PIE: Net Mode = Play As Listen Server, Number of Players = 2.
- [ ] **E-2.** 호스트와 클라이언트가 서로의 걷기, 회전, 점프를 본다.
- [ ] **E-3.** 클라이언트 화면에서 이동 중 위치가 튀지 않는다.
- [ ] **E-4.** 클라이언트 쪽 캐릭터도 입력이 먹는다 (매핑 컨텍스트가 `PawnClientRestart`에서 등록되는지).
- [ ] **E-5.** 호스트와 클라이언트 양쪽에서 체력이 100 / 100으로 보인다 (`UHBHealthComponent` 디테일 패널).

### F. 마무리

- [ ] **F-1.** 커밋 (팀 규칙 태그). C++과 에셋을 나눠 커밋하면 리뷰가 쉽다.
- [ ] **F-2.** Develop 대상 PR, 승인 1개.
- [ ] **F-3.** Notion 개발일지 "26/12/7(월)" 페이지가 비어 있다. 한 일을 적는다.
- [ ] **F-4.** 2주차 규격 확정 안건 정리 (6절).

## 4. 요일별 순서

| 요일 | 작업 |
|---|---|
| 월 12/07 | A-1 ~ A-3 요청, B-1, C-1, C-2 |
| 화 12/08 | C-3, C-4, C-5 |
| 수 12/09 | D-1 ~ D-5, 혼자 PIE로 이동·점프 확인 |
| 목 12/10 | E-1 ~ E-5, 나온 문제 수정 |
| 금 12/11 | F-1 ~ F-4 |

## 5. 완료 기준 (안)

"파트별 주간 개발 목표" 문서를 읽지 못해 내가 잡은 기준이다. 기획서의 "각 단계는 2인 이상 리슨 서버에서 동작해야 완료" 규칙을 따랐다.

- 2인 리슨 서버 PIE에서 호스트와 클라이언트가 서로의 걷기·점프를 끊김 없이 본다.
- 이동 속도와 카메라 값이 코드가 아니라 `DA_Player_Default`에서 나온다.
- 입력이 Enhanced Input과 System Spec 4.3의 액션 이름으로 연결돼 있다.
- `L_Test_Player`에서 다른 파트 폴더를 고치지 않고 캐릭터가 스폰된다.
- PR이 Develop에 머지돼 다른 파트가 `BP_HBPlayerCharacter`를 쓸 수 있다.

## 6. 이번 주에 하지 않는 것

| 항목 | 예정 주차 |
|---|---|
| 조준 줌, 카메라 보간, 벽 충돌 조정, `bIsAiming` 복제 | 2주 |
| `UHBPlayerAnimInstance`, 8방향 스트레이프, 에임 오프셋 | 3주 |
| 질주 (`IA_Sprint`, 속도 650, `State.Player.Sprinting`), 다운·소생 반응 | 4주 |
| 사격·재장전 입력 전달, 조준점 제공, 반동 | 2주 규격 확정 뒤 (Combat과 맞춤) |
| 상호작용 입력 (`IA_Interact`) | Core의 `Server_Interact` 구현 뒤 |

캘린더는 질주를 4주차 "질주·소생 동작"에 뒀다. 이것이 질주 기능 전체인지 질주 애니메이션만인지는 주간 목표 문서에서 확인해야 한다. 기능 전체가 1주차 몫이라면 A-1이 이번 주에 필요해진다.

**2주차 규격 확정 때 가져갈 안건** (F-4)

- `bIsAiming`을 캐릭터가 갖는지 `UWeaponComponent`가 갖는지 (System Spec 4.1은 둘을 함께 적었다)
- Combat과의 연결 인터페이스: `IHBAimProvider`, `IHBWeaponHandler`를 `Interfaces/`에 둘지
- 반동을 시점에 적용하는 주체
- 상호작용 대상을 누가 찾는지 (`RequestInteract(AActor*)`의 대상)
- 사망 시 관전 카메라 담당

## 7. 고쳐야 할 기존 문서

이번 Notion 수정으로 아래 문서가 맞지 않게 됐다. 1주차 작업과 별개로 고쳐야 한다.

| 문서 | 맞지 않는 부분 |
|---|---|
| `Player_파트_작업_일정.md` | 전체 일정 (04/30 마감 가정, 0 ~ 6단계). 12주 캘린더로 다시 써야 한다 |
| `Player_클래스_구성_설계.md` | "Core가 아직 Develop에 없다"는 전제, `HBPlayerTags`, 4절의 Core 가정 |
| `Player_클래스_구성_코드.md` | `HBPlayerTags`, `FObjectInitializer` 생성자 가정, 12절 "Core가 올라오기 전에 먼저 빌드하려면" |
