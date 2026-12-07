# Player 파트(Part 2) 클래스 구성 설계

작성일: 2026-12-07 (월) · 담당: Part 2 Player · 작업 ID: 0-2 (`Player_파트_작업_일정.md`)

기준 문서 (Notion "팀 프로젝트 공유문", 2026-12-07 기준):

- [System Spec] 보스러시 TPS — 코어 프로토타입 (MVP v0.1)
- 데이터 에셋 & 데이터 테이블 구조 명세
- 프로젝트 기본 구조
- 보스러시 협동 TPS 기본 기획서

이 문서는 v0.1 범위(이동·질주·ADS, 다운·소생 반응)의 클래스 구성을 정한다. v0.2의 무기 교체·소모품·능력치 연동은 6절에 확장 지점만 적는다. 클래스별 실제 코드는 `Player_클래스_구성_코드.md`에 있다.

**이 설계는 초안이다.** Core의 `Types/`, `Interfaces/`, `Core/`가 아직 Develop에 없어서(`Source/BossRush/`는 `.gitkeep`뿐) `AHBCharacterBase`, `UHBHealthComponent`, `AHBPlayerState`의 실제 모양은 확인하지 못했다. Core가 올라오면 2절과 4절을 다시 맞춘다.

## 1. 클래스 목록

모두 `Source/BossRush/Player/`에 `.h`와 `.cpp`를 같이 둔다.

| 클래스 | 부모 | 책임 | 관련 작업 ID |
|---|---|---|---|
| `AHBPlayerCharacter` | `AHBCharacterBase` (Core) | 컴포넌트 조립, 입력 바인딩, 조준·질주 상태 보유와 복제, 생존 상태에 따른 행동 제한 | 1-2, 1-3, 2-3, 3-1 |
| `UHBPlayerMovementComponent` | `UCharacterMovementComponent` | 질주·조준·다운 속도를 클라이언트 예측 포함해 처리 | 1-4, 1-6, 2-2 |
| `UHBPlayerCameraComponent` | `UActorComponent` | 스프링암 길이·오프셋·FOV를 Hip ↔ ADS로 보간, 화면 중앙 조준점 트레이스 | 1-5, 2-1, 2-6 |
| `UHBPlayerAnimInstance` | `UAnimInstance` | System Spec 3장의 변수를 읽어 캐시 (캐릭터 상태는 고치지 않음) | 2-4, 2-5, 3-1, 3-2 |
| `UHBPlayerStatsDataAsset` | `UPrimaryDataAsset` | 데이터 명세 2.1의 필드 전부 (`DA_Player_Default`) | 1-1 |
| `UHBPlayerInputConfig` | `UDataAsset` | `IMC_Default`와 `IA_*` 8개 참조를 한 곳에 모음 | 1-3 |

작업 일정의 0-2에는 캐릭터, AnimInstance, `UHBPlayerStatsDataAsset` 세 개만 적혀 있다. 이동 컴포넌트, 카메라 컴포넌트, 입력 설정 에셋은 이 설계에서 추가한 것이고, 이유는 3절에 있다.

클래스는 아니지만 `HBPlayerTags.h/.cpp`에 `State.Player.*` 네이티브 태그를 둔다.

### 컴포넌트 구성

캐릭터에는 로직을 두지 않고 연결만 맡긴다.

```
AHBPlayerCharacter
 ├─ UHBPlayerMovementComponent   (기본 CharacterMovementComponent를 교체)
 ├─ USpringArmComponent ─ UCameraComponent
 ├─ UHBPlayerCameraComponent     (위 둘을 구동)
 ├─ UHBHealthComponent           (Core. CharacterBase가 소유한다고 가정)
 └─ UWeaponComponent             (Combat. BP_ 래퍼에서 부착)
```

### 에셋

| 에셋 | 위치 | 내용 |
|---|---|---|
| `BP_HBPlayerCharacter` | `Content/Player/` | 메시, 애님 BP, DataAsset 지정만 한다 |
| `ABP_Player` | `Content/Player/` | `UHBPlayerAnimInstance`를 부모로 하는 애님 BP |
| `DA_Player_Default` | `Content/Data/Player/` | `UHBPlayerStatsDataAsset` |
| `DA_PlayerInput` | `Content/Data/Player/` | `UHBPlayerInputConfig` |
| `IMC_Default`, `IA_*` | `Content/Player/Input/` | System Spec 4.3의 이름 그대로 |

## 2. 클래스별 구성

### 2.1 AHBPlayerCharacter

| 구분 | 멤버 | 설명 |
|---|---|---|
| 설정 | `PlayerStats` (`UHBPlayerStatsDataAsset*`, EditDefaultsOnly) | 수치의 유일한 출처 |
| 설정 | `InputConfig` (`UHBPlayerInputConfig*`, EditDefaultsOnly) | 입력 에셋 참조 |
| 복제 | `bIsAiming` (ReplicatedUsing = `OnRep_IsAiming`, `COND_SkipOwner`) | 조준 상태 |
| 복제 | `bIsSprinting` (ReplicatedUsing = `OnRep_IsSprinting`, `COND_SkipOwner`) | 질주 상태 |
| 조회 | `IsAiming()`, `IsSprinting()`, `IsMoving()`, `CanAim()`, `CanSprint()` | 다른 클래스가 읽는 창구 |
| 조준 | `GetAimPoint(FVector& OutPoint)` | 카메라 컴포넌트의 1차 트레이스 결과를 전달 |
| 반동 | `AddRecoil(float Pitch, float Yaw)` | 로컬 컨트롤러의 시점에 더함 |
| 입력 | `SetupPlayerInputComponent`, `PawnClientRestart` | 액션 바인딩, 매핑 컨텍스트 등록 |
| 무기 호출 | `GetWeaponHandler()` | `IHBWeaponHandler`를 구현한 컴포넌트를 찾아 `StartFire`, `StopFire`, `Reload`를 호출 |
| 방송 | `GetAimStateChangedDelegate()` | 조준 상태가 바뀔 때 Combat에 알리는 델리게이트 |
| 반응 | `HandleLifeStateChanged(...)` | `AHBPlayerState::OnLifeStateChanged`에 바인딩 |

- 조준 시에는 `bUseControllerRotationYaw = true`, `bOrientRotationToMovement = false`로 바꿔 캐릭터가 카메라 방향을 보게 한다. 평상시는 반대다.
- 서버 `BeginPlay`에서 `PlayerStats->MaxHP`를 `UHBHealthComponent`에 넘긴다.
- 입력 핸들러는 `CanAim()`, `CanSprint()`를 먼저 확인한다. 다운·사망 상태면 둘 다 false다.

### 2.2 UHBPlayerMovementComponent

| 멤버 | 설명 |
|---|---|
| `bWantsToSprint`, `bWantsToAim` | 로컬 입력이 세우는 요청 플래그 |
| `bIsDowned` | 생존 상태에서 받아 세움 (서버가 결정, 복제된 `LifeState`에서 파생) |
| `GetMaxSpeed()` 오버라이드 | 아래 우선순위로 속도 반환 |
| `FSavedMove_HBPlayer`, `FNetworkPredictionData_Client_HBPlayer` | `FLAG_Custom_0`(질주), `FLAG_Custom_1`(조준)을 서버로 전송 |
| `UpdateFromCompressedFlags()` | 서버가 플래그를 받아 같은 상태로 시뮬레이션 |

속도 우선순위는 다운 > 조준 > 질주 > 걷기다.

| 상태 | 속도 | 값 (`DA_Player_Default`) |
|---|---|---|
| 다운 | `DownedCrawlSpeed` | 120 |
| 조준 | `WalkSpeed × ADSSpeedMultiplier` | 270 |
| 질주 | `SprintSpeed` | 650 |
| 걷기 | `WalkSpeed` | 450 |

질주는 이동 입력이 있고 조준 중이 아닐 때만 유지된다. 평상시에는 캐릭터가 이동 방향으로 돌기 때문에 방향 제한은 두지 않는다.

### 2.3 UHBPlayerCameraComponent

| 멤버 | 설명 |
|---|---|
| `Initialize(USpringArmComponent*, UCameraComponent*, const UHBPlayerStatsDataAsset*)` | 캐릭터가 `BeginPlay`에서 호출 |
| `SetAiming(bool)` | 목표값을 Hip 또는 ADS로 전환 |
| `TickComponent` | `TargetArmLength`, `SocketOffset`, `FieldOfView`를 `FInterpTo`로 보간 |
| `TraceAimPoint(FVector& OutPoint)` | 카메라에서 화면 중앙으로 `CrosshairTraceDistance`만큼 트레이스. 맞은 것이 없으면 끝점을 반환 |

| 값 | Hip | ADS |
|---|---|---|
| ArmLength | 300 | 120 |
| SocketOffset | (0, 60, 20) | (0, 45, 15) |
| FOV | 90 | 65 |
| InterpSpeed | 12 | 12 |

- 로컬 플레이어가 아니면 Tick을 끈다.
- 벽 충돌은 스프링암의 `bDoCollisionTest`를 쓰고, 프로브 크기와 채널만 맞춘다.
- 조준점 트레이스는 자기 캐릭터를 무시한다. 총구에서 조준점까지의 2차 트레이스는 Combat이 한다.

### 2.4 UHBPlayerAnimInstance

`NativeUpdateAnimation`에서 아래 값을 읽어 캐시한다. 캐릭터 상태를 바꾸는 코드는 넣지 않는다.

| 계층 | 변수 | 읽는 곳 |
|---|---|---|
| 하체 | `GroundSpeed` | 이동 컴포넌트 속도의 수평 크기 |
| 하체 | `Direction` | 속도와 액터 회전의 각도 (-180 ~ 180) |
| 하체 | `bIsFalling` | `IsFalling()` |
| 하체 | `bShouldMove` | 가속 입력이 있고 `GroundSpeed > 3.0` |
| 상체 | `bIsAiming` | 캐릭터 |
| 상체 | `AimPitch`, `AimYaw` | `GetBaseAimRotation()`과 액터 회전의 차 (-90 ~ 90) |
| 상체 | `bIsReloading` | Combat (4절의 조회 창구) |
| 전신 | `bIsDowned` | `AHBPlayerState`의 `LifeState` |
| 전신 | `bIsReviving` | Core (소생 진행 상태의 출처는 미정) |

### 2.5 UHBPlayerStatsDataAsset

데이터 명세 2.1의 필드를 그대로 둔다. 모두 `EditDefaultsOnly` + `BlueprintReadOnly`이고 런타임에 바꾸지 않는다.

| Category | 필드 |
|---|---|
| Stats | `MaxHP` |
| Movement | `WalkSpeed`, `SprintSpeed`, `ADSSpeedMultiplier`, `DownedCrawlSpeed` |
| Camera | `HipArmLength`, `ADSArmLength`, `HipSocketOffset`, `ADSSocketOffset`, `HipFOV`, `ADSFOV`, `CameraInterpSpeed` |
| Aim | `CrosshairTraceDistance` |

### 2.6 UHBPlayerInputConfig

| 필드 | 타입 |
|---|---|
| `DefaultMappingContext` | `UInputMappingContext*` |
| `MoveAction`, `LookAction` | `UInputAction*` (Axis2D) |
| `SprintAction`, `JumpAction`, `AimAction`, `FireAction`, `ReloadAction`, `InteractAction` | `UInputAction*` (Bool) |

## 3. 설계 결정과 이유

| 결정 | 이유 |
|---|---|
| 이동 속도를 커스텀 이동 컴포넌트에서 처리한다 | `MaxWalkSpeed`를 RPC로 바꾸면 클라이언트 화면에서 질주 시작과 끝에 위치 보정이 튄다. 이동 예측에 같이 실어 보내면 서버와 클라이언트가 같은 속도로 계산한다 |
| 조준·질주 상태를 Server RPC 없이 이동 플래그로 서버에 전달한다 | 서버가 플래그를 받는 시점에 복제 변수에 반영하면 경로가 하나로 줄어든다 |
| `bIsAiming`, `bIsSprinting`은 `COND_SkipOwner`로 복제한다 | 본인은 예측값을 쓰고, 다른 플레이어만 복제값을 받는다. 서버 값이 늦게 도착해 본인 상태를 되돌리는 일을 막는다 |
| 카메라 로직을 별도 컴포넌트로 뺀다 | 캐릭터 Tick에 보간이 섞이지 않고, 로컬 플레이어만 Tick하도록 끄기 쉽다 |
| 상하 조준 각도는 변수를 추가하지 않고 `GetBaseAimRotation()`으로 읽는다 | 엔진이 `RemoteViewPitch`를 이미 복제한다 |
| 생존 상태를 Player가 갖지 않고 구독만 한다 | 다운·소생 판정은 Core 몫이다. Player는 `OnLifeStateChanged`에 반응해 입력 차단과 속도 전환만 한다 |
| 매핑 컨텍스트를 캐릭터의 `PawnClientRestart()`에서 등록한다 | Core 소유인 `AHBPlayerController`를 고치지 않는다. 리스폰·맵 이동 뒤에도 다시 등록된다 |
| 입력 에셋 참조를 DataAsset 하나로 모은다 | 캐릭터 헤더에 `UInputAction*`가 8개 늘어서는 것을 막고, v0.2에서 액션이 늘어도 캐릭터를 덜 고친다 |

### 상태 표현 (GameplayTags)

작업 일정 4절의 임시안은 "캐릭터 상태는 태그로 두고, AnimInstance가 태그를 읽어 bool로 캐시한다"이다. 이 설계는 다음과 같이 맞춘다.

- 네트워크로 보내는 것은 bool 두 개(`bIsAiming`, `bIsSprinting`)다.
- 캐릭터는 Setter와 OnRep에서 로컬 태그 컨테이너에 `State.Player.Aiming`, `State.Player.Sprinting`을 넣고 뺀다.
- 다른 파트는 태그로 조회한다.

태그 컨테이너를 누가 소유하는지(CharacterBase인지 캐릭터인지)는 Core 구현을 보고 정한다.

## 4. 다른 파트와의 접점

작업 규칙에 따라 다른 파트 클래스를 직접 `#include`하지 않는다. Core는 부모 클래스라 예외다.

| 상대 | 내용 | 방식 |
|---|---|---|
| Combat | 사격·재장전 입력 전달 | `UWeaponComponent`가 `IHBWeaponHandler`를 구현하고, 캐릭터가 `StartFire`, `StopFire`, `Reload`를 호출 |
| Combat | 조준 정보 제공 | 캐릭터가 `IHBAimProvider`를 구현: `GetAimPoint()`, `IsAiming()`, `IsMoving()` |
| Combat | 반동 | Combat이 반동량을 넘기면 `IHBAimProvider::AddRecoil()`이 시점에 적용 |
| Combat | 재장전 상태 조회 | AnimInstance가 `IHBWeaponHandler::IsReloading()`을 읽음 |
| Core | 상호작용 | `IA_Interact` → 화면 중앙 트레이스로 대상 탐색 → `AHBPlayerController::RequestInteract(Target)` |
| Core | 체력 초기화 | 서버에서 `MaxHP`를 `UHBHealthComponent`에 전달 |
| Core | 생존 상태 | `AHBPlayerState::OnLifeStateChanged` 구독 |
| UI | 조준 상태 | `UWeaponComponent`가 캐릭터의 조준 상태를 읽어 `FOnAimStateChanged`로 방송 (작업 일정 임시안) |

### Core에 요청할 것

- **`Interfaces/HBAimProvider.h`**: `GetAimPoint`, `IsAiming`, `IsMoving`, `AddRecoil`을 묶은 인터페이스. 캐릭터가 구현하고 Combat이 `Player/` 헤더 없이 호출한다.
- **`Interfaces/HBWeaponHandler.h`**: `StartFire`, `StopFire`, `Reload`, `IsReloading`을 묶은 인터페이스. `UWeaponComponent`가 구현하고 Player가 `Combat/` 헤더 없이 호출한다. 캐릭터의 델리게이트에 Combat이 바인딩하는 방식은 Combat이 `Player/` 헤더를 include해야 해서 쓰지 않는다.
- **`AHBCharacterBase`의 `FObjectInitializer` 생성자**: 없으면 기본 이동 컴포넌트를 `UHBPlayerMovementComponent`로 교체할 수 없다.

상태 태그는 네이티브 태그로 코드에서 등록하므로 설정 파일 수정을 요청하지 않는다. Core가 `Types/`에 같은 태그를 정의하면 그쪽을 쓴다.

## 5. 정해야 할 것

작업 일정 4절의 미결 항목 중 이 설계에 바로 걸리는 것이다. 대면 회의 안건(0-3)에 넣는다.

| 항목 | 이 설계의 가정 | 달라지면 바뀌는 곳 |
|---|---|---|
| `bIsAiming`의 소유 | 캐릭터가 갖고 Combat이 읽는다 | Combat이 가지면 캐릭터와 이동 컴포넌트가 무기 쪽을 조회해야 한다 |
| 조준 가능 여부 판단 | `CanAim()`은 생존 상태만 본다 | 재장전 중 조준 차단 같은 규칙이 생기면 Combat에 질의하는 훅을 추가한다 |
| `bIsReviving`의 출처 | Core가 소생 진행 상태를 복제한다 | Player가 만들어야 하면 3-2에 복제 변수를 추가한다 |
| 사격 판정 방식 | 클라이언트 판정 + 서버 검증 | 서버 트레이스면 조준점을 서버에서도 계산해야 해서 `TraceAimPoint`의 로컬 전용 가정이 깨진다 |
| `AHBCharacterBase`의 내용 | 체력 컴포넌트를 소유하고 `IDamageable`을 구현한다 | 실제 구현에 맞춰 2.1을 고친다 |

## 6. v0.2 확장 지점

| 작업 | 바뀌는 곳 |
|---|---|
| 4-1 능력치 연동 | 이동 컴포넌트의 `GetMaxSpeed()`와 `MaxHP` 초기화가 DataAsset 대신 능력치 컴포넌트의 최종값을 읽는다. 속도 우선순위는 그대로다 |
| 4-2 무기 교체 | `UHBPlayerInputConfig`에 액션 추가, `IHBWeaponHandler`에 함수 추가 |
| 4-3 소모품 사용 | 위와 같다 |
| 4-5 러시 단계별 입력 전환 | `PawnClientRestart()`의 매핑 컨텍스트 등록을 러시 단계에 따라 바꾼다 |

## 7. 구현 순서

1. `UHBPlayerStatsDataAsset`, `UHBPlayerInputConfig` (1-1, 1-3)
2. `AHBPlayerCharacter` 뼈대와 이동·시점·점프 입력 (1-2, 1-3)
3. `UHBPlayerMovementComponent` 질주 예측 (1-4, 1-6)
4. `UHBPlayerCameraComponent` 숄더뷰와 벽 충돌 (1-5)
5. 조준: 카메라 보간, 조준 속도, 복제 (2-1 ~ 2-3)
6. `UHBPlayerAnimInstance` (2-4, 2-5)
7. 조준점 트레이스, 무기 입력 전달, 반동 (2-6, 2-7)
8. 다운·소생 반응과 상호작용 (3-1 ~ 3-4)

Core가 12/14까지 Develop에 올라오지 않으면 2번을 `ACharacter` 상속으로 먼저 만들고 나중에 부모를 바꾼다 (작업 일정 4절의 대안).
