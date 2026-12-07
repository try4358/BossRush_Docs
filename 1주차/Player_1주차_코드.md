# Player 파트(Part 2) 1주차 코드

작성일: 2026-12-07 (월) · 담당: Part 2 Player · 대상 작업: `Player_1주차_작업_목록.md`의 C-1 ~ C-4

`Source/BossRush/Player/`에 만들 파일 6개의 코드다. 범위는 1주차 "캐릭터 이동·입력"(이동, 시점, 점프, 평상시 카메라)이다.

**이 코드는 빌드해 보지 않았다.** `Develop` `89dbbd4`의 Core 헤더에 맞춰 썼지만 컴파일과 PIE 확인은 아직이다.

## 1. 파일 목록

| 파일 | 내용 | 작업 ID |
|---|---|---|
| `HBPlayerStatsDataAsset.h/.cpp` | 플레이어 기동·카메라 수치 (`DA_Player_Default`) | C-1 |
| `HBPlayerInputConfig.h/.cpp` | 입력 에셋 참조 (`DA_PlayerInput`) | C-2 |
| `HBPlayerCharacter.h/.cpp` | 캐릭터 뼈대, 입력 바인딩 | C-3, C-4 |

브랜치는 `feature/Player/movement-input`이다 (`origin/Develop`에서 분기, 로컬에만 있음). 첫 push는 `git push -u origin feature/Player/movement-input`으로 한다.

소스는 `.editorconfig`대로 UTF-8, 탭 들여쓰기로 저장한다.

## 2. 이전 초안과 달라진 점

이전 코드 초안(`Player_클래스_구성_코드.md`, 커밋 `867e392`)을 1주차 범위와 실제 Core 코드에 맞춰 줄였다.

| 초안 | 이 코드 | 이유 |
|---|---|---|
| `AHBPlayerCharacter(const FObjectInitializer&)`로 이동 컴포넌트 교체 | 기본 생성자, 기본 `CharacterMovementComponent` | `AHBCharacterBase`에 `FObjectInitializer` 생성자가 없다 (작업 목록 A-1로 요청) |
| `HBPlayerTags.h/.cpp` | 만들지 않음 | `Types/HBGameplayTags.h`에 이미 있다. 이번 주에는 태그를 쓰지 않는다 |
| `UHBPlayerCameraComponent`가 카메라 구동 | 캐릭터가 Hip 값만 한 번 넣음 | 보간과 조준 전환은 2주차 |
| `InitializeHealth(MaxHP)` (가정) | `UHBHealthComponent::SetHealth(MaxHP, MaxHP)` | Core의 실제 함수 |
| Sprint, Aim, Fire, Reload, Interact 핸들러 | 없음 | 2 ~ 5주차 |
| `IHBAimProvider`, `IGameplayTagAssetInterface` 구현 | 없음 | 2주차 규격 확정 뒤 |

## 3. HBPlayerStatsDataAsset

### 3.1 Player/HBPlayerStatsDataAsset.h

기본값은 데이터 명세 2.1과 같다. 이번 주에 쓰는 값은 `MaxHP`, `WalkSpeed`, `HipArmLength`, `HipSocketOffset`, `HipFOV`뿐이지만, 에셋을 다시 만들지 않도록 필드를 모두 둔다.

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "HBPlayerStatsDataAsset.generated.h"

/**
 * 플레이어 기동과 카메라 값 (DA_Player_Default). 런타임에 바꾸지 않는다.
 * 다운·소생 규칙은 UHBGameRulesDataAsset에 있다.
 */
UCLASS(BlueprintType)
class BOSSRUSH_API UHBPlayerStatsDataAsset : public UPrimaryDataAsset
{
	GENERATED_BODY()

public:
	/** 기본 최대 체력. 캐릭터 레벨 보너스는 능력치에서 더한다. */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Stats", meta = (ClampMin = "1.0"))
	float MaxHP = 100.0f;

	/** cm/s */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0"))
	float WalkSpeed = 450.0f;

	/** cm/s */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0"))
	float SprintSpeed = 650.0f;

	/** 조준 중 이동 속도 배율 */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0", ClampMax = "1.0"))
	float ADSSpeedMultiplier = 0.6f;

	/** 다운 상태 이동 속도 (초안) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0"))
	float DownedCrawlSpeed = 120.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "0.0"))
	float HipArmLength = 300.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "0.0"))
	float ADSArmLength = 120.0f;

	/** 오른쪽 어깨 오프셋 (X, Y, Z) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera")
	FVector HipSocketOffset = FVector(0.0f, 60.0f, 20.0f);

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera")
	FVector ADSSocketOffset = FVector(0.0f, 45.0f, 15.0f);

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "5.0", ClampMax = "170.0"))
	float HipFOV = 90.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "5.0", ClampMax = "170.0"))
	float ADSFOV = 65.0f;

	/** Hip ↔ ADS 전환 보간 속도 */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "0.0"))
	float CameraInterpSpeed = 12.0f;

	/** 화면 중앙 조준점 계산 거리 (cm) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Aim", meta = (ClampMin = "0.0"))
	float CrosshairTraceDistance = 10000.0f;
};
```

### 3.2 Player/HBPlayerStatsDataAsset.cpp

```cpp
#include "Player/HBPlayerStatsDataAsset.h"
```

## 4. HBPlayerInputConfig

### 4.1 Player/HBPlayerInputConfig.h

필드는 System Spec 4.3의 액션 8개를 모두 둔다. 이번 주에 에셋을 연결하는 것은 `DefaultMappingContext`, Move, Look, Jump다.

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "HBPlayerInputConfig.generated.h"

class UInputAction;
class UInputMappingContext;

/**
 * 입력 에셋 참조 (DA_PlayerInput). 액션 이름은 System Spec 4.3과 같다.
 * 아직 쓰지 않는 액션은 비워 둔다.
 */
UCLASS(BlueprintType)
class BOSSRUSH_API UHBPlayerInputConfig : public UDataAsset
{
	GENERATED_BODY()

public:
	/** IMC_Default */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputMappingContext> DefaultMappingContext;

	/** IA_Move (Axis2D) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> MoveAction;

	/** IA_Look (Axis2D) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> LookAction;

	/** IA_Jump (Bool) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> JumpAction;

	/** IA_Sprint (Bool) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> SprintAction;

	/** IA_Aim (Bool) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> AimAction;

	/** IA_Fire (Bool) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> FireAction;

	/** IA_Reload (Bool) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> ReloadAction;

	/** IA_Interact (Bool, 소생·보상 상자·준비) */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> InteractAction;
};
```

### 4.2 Player/HBPlayerInputConfig.cpp

```cpp
#include "Player/HBPlayerInputConfig.h"
```

## 5. HBPlayerCharacter

### 5.1 Player/HBPlayerCharacter.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Core/HBCharacterBase.h"
#include "HBPlayerCharacter.generated.h"

class UCameraComponent;
class UHBPlayerInputConfig;
class UHBPlayerStatsDataAsset;
class USpringArmComponent;
struct FInputActionValue;

/**
 * 플레이어 캐릭터 (3인칭, 숄더뷰). 1주차 범위: 이동·시점·점프 입력과 기본 카메라.
 * 수치는 PlayerStats(DA_Player_Default)에서 읽는다. 메시와 애님 BP는 BP_HBPlayerCharacter에서 지정한다.
 */
UCLASS()
class BOSSRUSH_API AHBPlayerCharacter : public AHBCharacterBase
{
	GENERATED_BODY()

public:
	AHBPlayerCharacter();

protected:
	virtual void BeginPlay() override;
	virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;

	/** 본인 클라이언트(호스트 포함)에서만 불린다. 리스폰과 맵 이동 뒤에도 다시 불린다. */
	virtual void PawnClientRestart() override;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<USpringArmComponent> SpringArm;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<UCameraComponent> FollowCamera;

	/** DA_Player_Default */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Player|Data")
	TObjectPtr<UHBPlayerStatsDataAsset> PlayerStats;

	/** DA_PlayerInput */
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Player|Data")
	TObjectPtr<UHBPlayerInputConfig> InputConfig;

private:
	/** PlayerStats의 이동 속도와 평상시(Hip) 카메라 값을 컴포넌트에 넣는다. 모든 머신에서 실행한다. */
	void ApplyPlayerStats();

	void Input_Move(const FInputActionValue& Value);
	void Input_Look(const FInputActionValue& Value);
	void Input_JumpStarted();
	void Input_JumpCompleted();
};
```

### 5.2 Player/HBPlayerCharacter.cpp

```cpp
#include "Player/HBPlayerCharacter.h"

#include "Camera/CameraComponent.h"
#include "Components/CapsuleComponent.h"
#include "Core/HBHealthComponent.h"
#include "Engine/LocalPlayer.h"
#include "EnhancedInputComponent.h"
#include "EnhancedInputSubsystems.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "GameFramework/PlayerController.h"
#include "GameFramework/SpringArmComponent.h"
#include "InputActionValue.h"
#include "Player/HBPlayerInputConfig.h"
#include "Player/HBPlayerStatsDataAsset.h"

DEFINE_LOG_CATEGORY_STATIC(LogHBPlayer, Log, All);

AHBPlayerCharacter::AHBPlayerCharacter()
{
	PrimaryActorTick.bCanEverTick = false;

	GetCapsuleComponent()->InitCapsuleSize(42.0f, 96.0f);

	// 평상시: 캐릭터는 이동 방향을 보고, 카메라만 컨트롤러를 따른다
	bUseControllerRotationPitch = false;
	bUseControllerRotationYaw = false;
	bUseControllerRotationRoll = false;

	UCharacterMovementComponent* Movement = GetCharacterMovement();
	Movement->bOrientRotationToMovement = true;
	Movement->RotationRate = FRotator(0.0f, 540.0f, 0.0f);

	SpringArm = CreateDefaultSubobject<USpringArmComponent>(TEXT("SpringArm"));
	SpringArm->SetupAttachment(GetRootComponent());
	SpringArm->bUsePawnControlRotation = true;

	FollowCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FollowCamera"));
	FollowCamera->SetupAttachment(SpringArm, USpringArmComponent::SocketName);
	FollowCamera->bUsePawnControlRotation = false;
}

void AHBPlayerCharacter::BeginPlay()
{
	Super::BeginPlay();

	if (!PlayerStats)
	{
		UE_LOG(LogHBPlayer, Error, TEXT("%s: PlayerStats가 지정되지 않았습니다. BP_HBPlayerCharacter에서 DA_Player_Default를 지정하세요."), *GetName());
		return;
	}

	ApplyPlayerStats();

	// 체력은 서버에서만 바꾼다. SetHealth가 OnRep을 직접 불러 호스트 화면도 갱신한다.
	if (HasAuthority() && HealthComponent)
	{
		HealthComponent->SetHealth(PlayerStats->MaxHP, PlayerStats->MaxHP);
	}
}

void AHBPlayerCharacter::ApplyPlayerStats()
{
	// 서버와 클라이언트가 같은 에셋을 읽으므로 양쪽에서 같은 속도로 이동을 계산한다
	GetCharacterMovement()->MaxWalkSpeed = PlayerStats->WalkSpeed;

	// 평상시(Hip) 값만 넣는다. 조준 전환과 보간은 2주차에 추가한다.
	SpringArm->TargetArmLength = PlayerStats->HipArmLength;
	SpringArm->SocketOffset = PlayerStats->HipSocketOffset;
	FollowCamera->SetFieldOfView(PlayerStats->HipFOV);
}

void AHBPlayerCharacter::PawnClientRestart()
{
	Super::PawnClientRestart();

	if (!InputConfig || !InputConfig->DefaultMappingContext)
	{
		UE_LOG(LogHBPlayer, Error, TEXT("%s: InputConfig 또는 DefaultMappingContext가 없습니다."), *GetName());
		return;
	}

	if (const APlayerController* PlayerController = Cast<APlayerController>(GetController()))
	{
		if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PlayerController->GetLocalPlayer()))
		{
			// 다시 불려도 중복 등록되지 않게 지우고 넣는다
			Subsystem->RemoveMappingContext(InputConfig->DefaultMappingContext);
			Subsystem->AddMappingContext(InputConfig->DefaultMappingContext, 0);
		}
	}
}

void AHBPlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
	Super::SetupPlayerInputComponent(PlayerInputComponent);

	UEnhancedInputComponent* Input = Cast<UEnhancedInputComponent>(PlayerInputComponent);
	if (!Input || !InputConfig)
	{
		UE_LOG(LogHBPlayer, Error, TEXT("%s: EnhancedInputComponent 또는 InputConfig가 없습니다."), *GetName());
		return;
	}

	if (InputConfig->MoveAction)
	{
		Input->BindAction(InputConfig->MoveAction, ETriggerEvent::Triggered, this, &ThisClass::Input_Move);
	}

	if (InputConfig->LookAction)
	{
		Input->BindAction(InputConfig->LookAction, ETriggerEvent::Triggered, this, &ThisClass::Input_Look);
	}

	if (InputConfig->JumpAction)
	{
		Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Started, this, &ThisClass::Input_JumpStarted);
		Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Completed, this, &ThisClass::Input_JumpCompleted);
		Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Canceled, this, &ThisClass::Input_JumpCompleted);
	}
}

void AHBPlayerCharacter::Input_Move(const FInputActionValue& Value)
{
	const FVector2D Axis = Value.Get<FVector2D>();
	if (!Controller || Axis.IsNearlyZero())
	{
		return;
	}

	// 카메라가 보는 수평 방향을 기준으로 움직인다
	const FRotator YawRotation(0.0f, Controller->GetControlRotation().Yaw, 0.0f);
	const FRotationMatrix YawMatrix(YawRotation);

	AddMovementInput(YawMatrix.GetUnitAxis(EAxis::X), Axis.Y);	// 앞뒤
	AddMovementInput(YawMatrix.GetUnitAxis(EAxis::Y), Axis.X);	// 좌우
}

void AHBPlayerCharacter::Input_Look(const FInputActionValue& Value)
{
	// 상하 방향 부호는 IMC_Default의 Negate 모디파이어로 맞춘다
	const FVector2D Axis = Value.Get<FVector2D>();
	AddControllerYawInput(Axis.X);
	AddControllerPitchInput(Axis.Y);
}

void AHBPlayerCharacter::Input_JumpStarted()
{
	Jump();
}

void AHBPlayerCharacter::Input_JumpCompleted()
{
	StopJumping();
}
```

### 5.3 동작 설명

| 함수 | 실행되는 곳 | 하는 일 |
|---|---|---|
| 생성자 | 모든 머신 | 캡슐 크기, 회전 방식, 스프링암·카메라 생성 |
| `BeginPlay` | 모든 머신 | `ApplyPlayerStats()`. 서버만 체력 초기화 |
| `PawnClientRestart` | 본인 클라이언트 (호스트 포함) | `IMC_Default` 등록 |
| `SetupPlayerInputComponent` | 본인 클라이언트 (호스트 포함) | Move, Look, Jump 바인딩 |

- 이동 복제는 `ACharacter`와 `CharacterMovementComponent`가 처리한다. 이번 주에는 복제 변수나 RPC를 추가하지 않는다.
- `AHBPlayerController`는 Core 소유라 고치지 않는다. 매핑 컨텍스트를 캐릭터에서 등록하는 이유다.
- `PlayerStats`나 `InputConfig`가 비어 있으면 로그에 Error를 남기고 그 단계를 건너뛴다. 캐릭터는 스폰되지만 움직이지 않는다.

## 6. 코드에 남은 수치

"수치는 DataAsset에서 읽는다"는 규칙에서 벗어난 값이다. 데이터 명세 2.1에 해당 필드가 없어서 코드에 뒀다.

| 값 | 위치 | 상태 |
|---|---|---|
| 캡슐 크기 42 / 96 | 생성자 | 마네킹 기준 템플릿 값. 블루프린트에서 바꿀 수 있다 |
| 회전 속도 540 | 생성자 | 이동 방향으로 도는 속도. 블루프린트에서 바꿀 수 있다 |
| 점프 높이 | 넣지 않음 | 엔진 기본값(`JumpZVelocity` 420). 템플릿은 700이라 낮게 느껴질 수 있다 |

점프 높이나 회전 속도를 `DA_Player_Default`에 넣으려면 데이터 명세에 필드를 추가해야 한다. 팀에 먼저 물어본다.

## 7. 작성 후 할 일

1. `.uproject` 우클릭 → Generate Visual Studio project files. 새 파일을 추가했기 때문이다.
2. 에디터를 닫고 빌드한다 (작업 목록 C-5).
3. 에디터 작업 D-1 ~ D-5로 넘어간다.
   - `BP_HBPlayerCharacter`에서 `PlayerStats` = `DA_Player_Default`, `InputConfig` = `DA_PlayerInput`을 지정한다.
   - 메시는 위치 Z -96(캡슐 반높이만큼), 회전 Yaw -90으로 맞춘다. 코드에서는 메시를 건드리지 않는다.
   - `DA_PlayerInput`의 입력 에셋은 `Content/Player/Input/` 쪽을 고른다. 템플릿 원본(`Content/ThirdPerson/Input/`)과 이름이 같다.

## 8. 확인 항목

- [ ] 빌드 오류 없음
- [ ] 에디터의 Miscellaneous → Data Asset에서 `HBPlayerStatsDataAsset`, `HBPlayerInputConfig`를 고를 수 있다
- [ ] 혼자 PIE: WASD 이동, 마우스 시점, 스페이스 점프
- [ ] 이동 속도가 450이다 (`DA_Player_Default`의 `WalkSpeed`를 바꾸면 따라 바뀐다)
- [ ] 카메라가 오른쪽 어깨 뒤에 있다 (암 길이 300, 오프셋 (0, 60, 20), FOV 90)
- [ ] 2인 리슨 서버 PIE: 작업 목록 E-1 ~ E-5
