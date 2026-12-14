# Player 파트(Part 2) 2주차 코드

작성일: 2026-12-14 (월) · 담당: Part 2 Player · 대상 작업: `Player_2주차_작업_목록.md`의 C, D (바로 적용), E, F, G (결정된 뒤 적용)

범위는 2주차 "숄더뷰 카메라·조준"이다. 기준 코드는 `feature/Player/character` `3501473`이다.

**확인한 것과 확인하지 않은 것**

- 빌드: UE 5.5.4, `BossRushEditor` Win64 Development. 프로젝트 사본에서 (1) 3절까지 적용한 상태와 (2) 4 ~ 6절까지 모두 적용한 상태를 각각 빌드했고 둘 다 성공했다.
- **PIE 실행은 하지 않았다.** 카메라 움직임, 복제, 이동 보정은 8절로 직접 확인해야 한다.
- 실제 프로젝트에는 아직 아무것도 적용하지 않았다.

## 1. 파일 목록

| 파일 | 내용 | 작업 | 언제 |
|---|---|---|---|
| `Player/HBPlayerCharacter.h/.cpp` | 카메라 보간, 조준 상태, 조준점 | C, D | **바로** |
| `Player/HBPlayerMovementComponent.h/.cpp` | 새 파일. 조준 속도 예측 | E | 안건 3 뒤 |
| `Interfaces/HBAimProvider.h/.cpp`, `HBWeaponHandler.h/.cpp` | 새 파일. Combat 연결 (초안) | F | 안건 2 뒤 |
| `Core/HBCharacterBase.h/.cpp` | 생성자 변경. **Core 담당이 고친다** | E | 안건 3 |

`HBPlayerStatsDataAsset`과 `HBPlayerInputConfig`는 고치지 않는다. 조준 값과 `AimAction`이 이미 있다.

## 2. 설계 요약

| 할 일 | 실행되는 곳 | 방법 |
|---|---|---|
| 카메라 보간 | 본인 화면만 | `Tick`. `PawnClientRestart`에서 켠다 |
| 조준 시작·해제 | 본인 → 서버 → 다른 클라이언트 | 본인이 먼저 바꾸고 `Server_SetAiming`, 나머지는 `bIsAiming` 복제 |
| 조준 중 몸 방향 | 모든 머신 | `OnRep_IsAiming`에서 회전 방식 전환 |
| 조준점 | 본인 화면만 정확 | 카메라 → 화면 중앙 트레이스 |

## 3. HBPlayerCharacter (C, D)

아래는 파일 전체다. 1주차 코드에 더한 부분은 3.3에 정리했다.

### 3.1 Player/HBPlayerCharacter.h

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "CoreMinimal.h"
#include "Core/HBCharacterBase.h"
#include "HBPlayerCharacter.generated.h"

// 클래스 선언
class UCameraComponent;			// 카메라
class USpringArmComponent;		// 스프링암
class UHBPlayerInputConfig;		// 플레이어 입력
class UHBPlayerStatsDataAsset;	// 플레이어 스탯 데이터 에셋
struct FInputActionValue;		// 입력 액션 값

// 조준 상태가 바뀔 때 방송한다 (UI 바인딩용, 모든 머신)
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnAimStateChanged, bool, bIsAiming);

/**
 * 플레이어 캐릭터 (3인칭, 숄더뷰). 이동·시점·점프·조준 입력과 카메라를 맡는다.
 * 수치는 PlayerStats(DA_Player_Default)에서 읽는다.
 */
UCLASS()
class BOSSRUSH_API AHBPlayerCharacter : public AHBCharacterBase
{
	GENERATED_BODY()

public:
	AHBPlayerCharacter();

	// 본인 화면에서만 켜진다 (PawnClientRestart). 카메라 보간에 쓴다.
	virtual void Tick(float DeltaSeconds) override;
	virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

	UFUNCTION(BlueprintPure, Category = "Aim")
	bool IsAiming() const { return bIsAiming; }

	// 화면 중앙이 가리키는 지점. 본인 클라이언트에서만 정확하다.
	// 총구에서 이 지점까지의 2차 트레이스는 Combat이 한다.
	UFUNCTION(BlueprintPure, Category = "Aim")
	FVector GetAimPoint() const;

	UPROPERTY(BlueprintAssignable, Category = "Aim")
	FOnAimStateChanged OnAimStateChanged;

protected:
	virtual void BeginPlay() override;
	virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;

	// 본인 클라이언트에서만 호출된다. 리스폰 or 맵 이동 뒤에도 다시 호출된다
	virtual void PawnClientRestart() override;

	// 스프링 암
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<USpringArmComponent> SpringArm;

	// 캐릭터 기본 시점(조준X) 카메라
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<UCameraComponent> FollowCamera;

	// DA_Player_Default 에셋
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Player|Data")
	TObjectPtr<UHBPlayerStatsDataAsset> PlayerStats;

	// DA_PlayerInput 에셋
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Player|Data")
	TObjectPtr<UHBPlayerInputConfig> InputConfig;

	// 조준 상태. 본인은 입력 즉시 바꾸므로 본인에게는 복제하지 않는다.
	UPROPERTY(ReplicatedUsing = OnRep_IsAiming, VisibleInstanceOnly, BlueprintReadOnly, Category = "Aim")
	bool bIsAiming = false;

	UFUNCTION()
	void OnRep_IsAiming();

	UFUNCTION(Server, Reliable)
	void Server_SetAiming(bool bNewIsAiming);

private:
	// PlayerStats의 이동 속도, 기본 시점 카메라 값을 컴포넌트에 넣는다.
	void ApplyPlayerStats();

	// 조준 상태를 바꾼다. 본인 클라이언트에서 부르면 서버에도 알린다.
	void SetAiming(bool bNewIsAiming);

	// 스프링 암 길이, 오프셋, FOV를 조준 상태에 맞는 값으로 보간한다.
	void UpdateCamera(float DeltaSeconds);

	void Input_Move(const FInputActionValue& Value);
	void Input_Look(const FInputActionValue& Value);
	void Input_JumpStarted();
	void Input_JumpCompleted();
	void Input_AimStarted();
	void Input_AimCompleted();
};
```

### 3.2 Player/HBPlayerCharacter.cpp

```cpp
// Fill out your copyright notice in the Description page of Project Settings.


#include "Player/HBPlayerCharacter.h"

#include "Camera/CameraComponent.h"
#include "Components/CapsuleComponent.h"
#include "Core/HBHealthComponent.h"
#include "DrawDebugHelpers.h"
#include "Engine/LocalPlayer.h"
#include "EnhancedInputComponent.h"
#include "EnhancedInputSubsystems.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "GameFramework/PlayerController.h"
#include "GameFramework/SpringArmComponent.h"
#include "HAL/IConsoleManager.h"
#include "InputActionValue.h"
#include "Net/UnrealNetwork.h"
#include "Player/HBPlayerInputConfig.h"
#include "Player/HBPlayerStatsDataAsset.h"

DEFINE_LOG_CATEGORY_STATIC(LogHBPlayer, Log, All);

namespace HBPlayer
{
	// DefaultEngine.ini의 WeaponTrace 채널. Core가 ECC_WeaponTrace를 정의하면 그것으로 바꾼다.
	constexpr ECollisionChannel WeaponTraceChannel = ECC_GameTraceChannel2;
}

#if ENABLE_DRAW_DEBUG
// 콘솔에서 hb.Player.DrawAimPoint 1
static TAutoConsoleVariable<bool> CVarDrawAimPoint(
	TEXT("hb.Player.DrawAimPoint"),
	false,
	TEXT("본인 캐릭터의 조준점을 구로 표시한다."));
#endif

AHBPlayerCharacter::AHBPlayerCharacter()
{
	// Tick은 카메라 보간에만 쓴다. 본인 화면에서만 켜지도록 PawnClientRestart에서 켠다.
	PrimaryActorTick.bCanEverTick = true;
	PrimaryActorTick.bStartWithTickEnabled = false;

	GetCapsuleComponent()->InitCapsuleSize(42.0f, 96.0f);

	// 동료가 카메라와 캐릭터 사이를 지나가도 카메라가 앞으로 튀지 않게 한다.
	GetCapsuleComponent()->SetCollisionResponseToChannel(ECC_Camera, ECR_Ignore);
	GetMesh()->SetCollisionResponseToChannel(ECC_Camera, ECR_Ignore);

	// 캐릭터 회전은 컨트롤러를 따라가지 않는다. 카메라만 회전한다.
	bUseControllerRotationPitch = false;
	bUseControllerRotationYaw = false;
	bUseControllerRotationRoll = false;

	UCharacterMovementComponent* Movement = GetCharacterMovement();
	Movement->bOrientRotationToMovement = true;					// 캐릭터는 이동방향을 따라 회전한다. 조준 중에는 OnRep_IsAiming에서 바꾼다.
	Movement->RotationRate = FRotator(0.0f, 540.0f, 0.0f);		// 캐릭터 회전 속도

	SpringArm = CreateDefaultSubobject<USpringArmComponent>(TEXT("SpringArm"));
	SpringArm->SetupAttachment(GetRootComponent());
	SpringArm->bUsePawnControlRotation = true;					// 스프링암은 컨트롤러 회전을 따른다.

	FollowCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FollowCamera"));
	FollowCamera->SetupAttachment(SpringArm, USpringArmComponent::SocketName);		// 스프링암 끝에 카메라를 붙인다.
	FollowCamera->bUsePawnControlRotation = false;				// 카메라는 컨트롤러 회전을 따르지 않는다. -> 스프링암만 회전.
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

	// 체력은 서버에서만 관리. SetHealth가 OnRep을 직접 불러 화면 갱신
	if (HasAuthority() && HealthComponent)
	{
		HealthComponent->SetHealth(PlayerStats->MaxHP, PlayerStats->MaxHP);		// 체력 초기화
	}
}

void AHBPlayerCharacter::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);

	UpdateCamera(DeltaSeconds);

#if ENABLE_DRAW_DEBUG
	if (CVarDrawAimPoint.GetValueOnGameThread())
	{
		DrawDebugSphere(GetWorld(), GetAimPoint(), 8.0f, 12, FColor::Red);
	}
#endif
}

void AHBPlayerCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
	Super::GetLifetimeReplicatedProps(OutLifetimeProps);

	DOREPLIFETIME_CONDITION(AHBPlayerCharacter, bIsAiming, COND_SkipOwner);
}

void AHBPlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
	Super::SetupPlayerInputComponent(PlayerInputComponent);

	UEnhancedInputComponent* Input = Cast<UEnhancedInputComponent>(PlayerInputComponent);
	if (!Input || !InputConfig)
	{
		UE_LOG(LogHBPlayer, Error, TEXT("%s: EnhancedInputComponent 또는 InputConfig가 존재하지 않습니다."), *GetName());
		return;
	}

	/** InputConfig에 지정된 액션을 바인딩한다. **/
	// 이동
	if (InputConfig->MoveAction)
	{
		Input->BindAction(InputConfig->MoveAction, ETriggerEvent::Triggered, this, &ThisClass::Input_Move);
	}

	// 시점 회전
	if (InputConfig->LookAction)
	{
		Input->BindAction(InputConfig->LookAction, ETriggerEvent::Triggered, this, &ThisClass::Input_Look);
	}

	// 점프
	if (InputConfig->JumpAction)
	{
		Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Started, this, &ThisClass::Input_JumpStarted);
		Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Completed, this, &ThisClass::Input_JumpCompleted);
		Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Canceled, this, &ThisClass::Input_JumpCompleted);
	}

	// 조준 (누르고 있는 동안)
	if (InputConfig->AimAction)
	{
		Input->BindAction(InputConfig->AimAction, ETriggerEvent::Started, this, &ThisClass::Input_AimStarted);
		Input->BindAction(InputConfig->AimAction, ETriggerEvent::Completed, this, &ThisClass::Input_AimCompleted);
		Input->BindAction(InputConfig->AimAction, ETriggerEvent::Canceled, this, &ThisClass::Input_AimCompleted);
	}
}

void AHBPlayerCharacter::PawnClientRestart()
{
	Super::PawnClientRestart();

	// 카메라 보간은 본인 화면에서만 필요하다.
	SetActorTickEnabled(true);

	// 조준 키를 누른 채 다시 빙의되면 해제 입력이 오지 않을 수 있으므로 풀고 시작한다.
	SetAiming(false);

	if (!InputConfig || !InputConfig->DefaultMappingContext)
	{
		UE_LOG(LogHBPlayer, Error, TEXT("%s: InputConfig 또는 DefaultMappingContext가 존재하지 않습니다."), *GetName());
		return;
	}

	// Pawn을 Client가 소유(Possess)한 뒤, MappingContext 추가
	if (const APlayerController* PlayerController = Cast<APlayerController>(GetController()))
	{
		if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PlayerController->GetLocalPlayer()))
		{
			// 다시 호출되어도 중복 추가되지 않게 제거 후 추가한다.
			Subsystem->RemoveMappingContext(InputConfig->DefaultMappingContext);
			Subsystem->AddMappingContext(InputConfig->DefaultMappingContext, 0);
		}
	}
}

void AHBPlayerCharacter::ApplyPlayerStats()
{
	// 서버, 클라이언트 모두 같은 이동속도로 적용.
	GetCharacterMovement()->MaxWalkSpeed = PlayerStats->WalkSpeed;

	// 기본 시점 카메라 값으로 시작한다. 조준 전환은 UpdateCamera에서 한다.
	SpringArm->TargetArmLength = PlayerStats->HipArmLength;
	SpringArm->SocketOffset = PlayerStats->HipSocketOffset;
	FollowCamera->SetFieldOfView(PlayerStats->HipFOV);
}

void AHBPlayerCharacter::SetAiming(bool bNewIsAiming)
{
	if (bIsAiming == bNewIsAiming)
	{
		return;
	}

	bIsAiming = bNewIsAiming;

	// 호스트와 본인 클라이언트는 이 값을 복제받지 않으므로 직접 부른다.
	OnRep_IsAiming();

	// 본인 클라이언트는 서버 응답을 기다리지 않고 먼저 바꾼 뒤 서버에 알린다.
	if (!HasAuthority())
	{
		Server_SetAiming(bNewIsAiming);
	}
}

void AHBPlayerCharacter::Server_SetAiming_Implementation(bool bNewIsAiming)
{
	SetAiming(bNewIsAiming);
}

void AHBPlayerCharacter::OnRep_IsAiming()
{
	// 조준 중에는 이동 방향 대신 카메라(컨트롤러) 방향을 바라본다.
	UCharacterMovementComponent* Movement = GetCharacterMovement();
	Movement->bOrientRotationToMovement = !bIsAiming;
	Movement->bUseControllerDesiredRotation = bIsAiming;

	OnAimStateChanged.Broadcast(bIsAiming);
}

void AHBPlayerCharacter::UpdateCamera(float DeltaSeconds)
{
	if (!PlayerStats)
	{
		return;
	}

	const float TargetArmLength = bIsAiming ? PlayerStats->ADSArmLength : PlayerStats->HipArmLength;
	const FVector TargetOffset = bIsAiming ? PlayerStats->ADSSocketOffset : PlayerStats->HipSocketOffset;
	const float TargetFOV = bIsAiming ? PlayerStats->ADSFOV : PlayerStats->HipFOV;
	const float InterpSpeed = PlayerStats->CameraInterpSpeed;

	SpringArm->TargetArmLength = FMath::FInterpTo(SpringArm->TargetArmLength, TargetArmLength, DeltaSeconds, InterpSpeed);
	SpringArm->SocketOffset = FMath::VInterpTo(SpringArm->SocketOffset, TargetOffset, DeltaSeconds, InterpSpeed);
	FollowCamera->SetFieldOfView(FMath::FInterpTo(FollowCamera->FieldOfView, TargetFOV, DeltaSeconds, InterpSpeed));
}

FVector AHBPlayerCharacter::GetAimPoint() const
{
	const float TraceDistance = PlayerStats ? PlayerStats->CrosshairTraceDistance : 10000.0f;

	const APlayerController* PlayerController = Cast<APlayerController>(GetController());
	if (!PlayerController || !IsLocallyControlled())
	{
		// 다른 머신에는 이 플레이어의 카메라가 없다. 시선 방향으로 어림한 값만 준다.
		return GetPawnViewLocation() + GetBaseAimRotation().Vector() * TraceDistance;
	}

	FVector ViewLocation;
	FRotator ViewRotation;
	PlayerController->GetPlayerViewPoint(ViewLocation, ViewRotation);
	const FVector ViewDirection = ViewRotation.Vector();

	// 카메라가 캐릭터 뒤에 있으므로, 카메라와 캐릭터 사이의 물체에 맞지 않게 캐릭터 위치부터 쏜다.
	const double DistanceToCharacter = FMath::Max(0.0, FVector::DotProduct(GetActorLocation() - ViewLocation, ViewDirection));
	const FVector TraceStart = ViewLocation + ViewDirection * DistanceToCharacter;
	const FVector TraceEnd = ViewLocation + ViewDirection * TraceDistance;

	FHitResult Hit;
	const FCollisionQueryParams Params(SCENE_QUERY_STAT(HBAimPoint), false, this);
	const bool bHit = GetWorld()->LineTraceSingleByChannel(Hit, TraceStart, TraceEnd, HBPlayer::WeaponTraceChannel, Params);

	return bHit ? Hit.ImpactPoint : TraceEnd;
}

void AHBPlayerCharacter::Input_Move(const FInputActionValue& Value)
{
	const FVector2D Axis = Value.Get<FVector2D>();
	if (!Controller || Axis.IsNearlyZero())
	{
		return;
	}

	// 카메라의 수평 방향을 기준으로 캐릭터를 이동시킨다.
	const FRotator YawRotation(0.0f, Controller->GetControlRotation().Yaw, 0.0f);
	const FRotationMatrix YawMatrix(YawRotation);

	AddMovementInput(YawMatrix.GetUnitAxis(EAxis::X), Axis.Y);	// 전후 이동
	AddMovementInput(YawMatrix.GetUnitAxis(EAxis::Y), Axis.X);	// 좌우 이동
}

void AHBPlayerCharacter::Input_Look(const FInputActionValue& Value)
{
	// 상하 방향 부호는 IMC_Default의 Modifier -> Negate로 맞춘다.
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

void AHBPlayerCharacter::Input_AimStarted()
{
	SetAiming(true);
}

void AHBPlayerCharacter::Input_AimCompleted()
{
	SetAiming(false);
}
```

### 3.3 1주차 코드에서 달라진 점

| 위치 | 바뀐 것 | 작업 |
|---|---|---|
| 생성자 | Tick을 쓸 수 있게 하고 꺼 둔 채 시작. 캡슐과 메시가 `Camera` 채널을 무시 | C-2, C-4 |
| `Tick`, `UpdateCamera` | 암 길이, 오프셋, FOV 보간 | C-1 |
| `SetupPlayerInputComponent` | `AimAction` 바인딩 | D-2 |
| `PawnClientRestart` | Tick 켜기, 조준 풀기 | C-2 |
| `SetAiming`, `Server_SetAiming`, `OnRep_IsAiming` | 조준 상태 변경과 복제, 몸 방향 | D-3, D-4 |
| `GetAimPoint` | 조준점 | D-5 |
| `hb.Player.DrawAimPoint` | 조준점 표시 콘솔 변수 | D-6 |

### 3.4 동작 설명

**조준 상태가 퍼지는 순서**

| 누가 조준하나 | 순서 |
|---|---|
| 호스트 | `SetAiming` → 바로 적용 → 다른 클라이언트에 복제 |
| 클라이언트 | `SetAiming` → 본인 화면에 바로 적용 → `Server_SetAiming` → 서버에 적용 → 다른 클라이언트에 복제 |

- `COND_SkipOwner`라서 본인에게는 복제되지 않는다. 본인이 이미 바꾼 값을 늦게 도착한 값이 덮어쓰지 않게 하려는 것이다.
- 그래서 **서버가 조준을 거절하거나 강제로 푸는 기능은 아직 없다.** 다운이나 재장전 때 서버가 조준을 풀어야 하면 본인에게 알리는 방법을 추가해야 한다 (안건 1의 질문).

**`GetAimPoint()`**

- 카메라가 캐릭터 뒤에 있으므로, 시선 위에서 캐릭터와 나란한 지점부터 트레이스한다. 카메라와 캐릭터 사이의 물체는 맞지 않는다.
- 벽에 아주 가까이 서면 조준점이 총구보다 뒤에 있을 수 있다. 이때 총알이 뒤로 나가지 않게 하는 처리는 2차 트레이스를 맡은 Combat과 정한다.
- 플레이어의 캡슐과 메시는 `WeaponTrace`를 막는다 (기본값). 동료를 겨누면 조준점이 동료에게 잡힌다. 아군 사격 피해는 0이지만 총알이 동료에게 막힐지는 Combat이 정해야 한다.

**`FOnAimStateChanged`**: System Spec 5는 이 델리게이트를 `UWeaponComponent`에 뒀다. 안건 1의 제안대로 캐릭터로 옮긴 것이다. Combat도 같은 이름으로 선언하면 빌드가 깨지므로 미리 알린다.

## 4. 조준 이동 속도 (E, 안건 3 뒤)

조준 중 속도는 450 × 0.6 = 270 cm/s다. 3절 코드만으로는 조준해도 속도가 줄지 않는다.

### 4.1 Core/HBCharacterBase (Core에 요청)

```cpp
// HBCharacterBase.h
AHBCharacterBase(const FObjectInitializer& ObjectInitializer = FObjectInitializer::Get());
```

```cpp
// HBCharacterBase.cpp
AHBCharacterBase::AHBCharacterBase(const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer)
{
	HealthComponent = CreateDefaultSubobject<UHBHealthComponent>(TEXT("HealthComponent"));
}
```

### 4.2 Player/HBPlayerMovementComponent.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "HBPlayerMovementComponent.generated.h"

/**
 * 플레이어 이동. 조준 상태를 이동 예측(Saved Move)에 실어, 클라이언트와 서버가 같은 속도로 계산하게 한다.
 */
UCLASS()
class BOSSRUSH_API UHBPlayerMovementComponent : public UCharacterMovementComponent
{
	GENERATED_BODY()

public:
	virtual float GetMaxSpeed() const override;
	virtual void UpdateFromCompressedFlags(uint8 Flags) override;
	virtual FNetworkPredictionData_Client* GetPredictionData_Client() const override;

	void SetWantsToAim(bool bNewWantsToAim) { bWantsToAim = bNewWantsToAim; }
	bool WantsToAim() const { return bWantsToAim; }

	// 조준 중 속도 배율. DA_Player_Default의 ADSSpeedMultiplier를 캐릭터가 넣는다.
	float AimSpeedMultiplier = 1.0f;

protected:
	virtual bool ClientUpdatePositionAfterServerUpdate() override;

private:
	bool bWantsToAim = false;
};

/** 이동 한 번의 기록. 조준 여부를 함께 저장한다. */
class FHBSavedMove_Player : public FSavedMove_Character
{
	using Super = FSavedMove_Character;

public:
	virtual void Clear() override;
	virtual void SetMoveFor(ACharacter* Character, float InDeltaTime, FVector const& NewAccel, FNetworkPredictionData_Client_Character& ClientData) override;
	virtual bool CanCombineWith(const FSavedMovePtr& NewMove, ACharacter* Character, float MaxDelta) const override;
	virtual uint8 GetCompressedFlags() const override;

private:
	bool bSavedWantsToAim = false;
};

/** 위의 기록을 쓰게 하는 예측 데이터 */
class FHBNetworkPredictionData_Client_Player : public FNetworkPredictionData_Client_Character
{
	using Super = FNetworkPredictionData_Client_Character;

public:
	explicit FHBNetworkPredictionData_Client_Player(const UCharacterMovementComponent& ClientMovement);

	virtual FSavedMovePtr AllocateNewMove() override;
};
```

### 4.3 Player/HBPlayerMovementComponent.cpp

```cpp
#include "Player/HBPlayerMovementComponent.h"

#include "GameFramework/Character.h"
#include "Player/HBPlayerCharacter.h"

float UHBPlayerMovementComponent::GetMaxSpeed() const
{
	const float MaxSpeed = Super::GetMaxSpeed();

	// 공중에서는 줄이지 않는다. 점프 중 조준했을 때 갑자기 느려지지 않게 한다.
	return (bWantsToAim && IsMovingOnGround()) ? MaxSpeed * AimSpeedMultiplier : MaxSpeed;
}

void UHBPlayerMovementComponent::UpdateFromCompressedFlags(uint8 Flags)
{
	Super::UpdateFromCompressedFlags(Flags);

	bWantsToAim = (Flags & FSavedMove_Character::FLAG_Custom_0) != 0;

	// 이 함수는 클라이언트가 이동을 재생할 때도 불린다. 캐릭터 상태는 서버에서만 바꾼다.
	if (CharacterOwner && CharacterOwner->HasAuthority())
	{
		if (AHBPlayerCharacter* PlayerCharacter = Cast<AHBPlayerCharacter>(CharacterOwner))
		{
			PlayerCharacter->SetAiming(bWantsToAim);
		}
	}
}

bool UHBPlayerMovementComponent::ClientUpdatePositionAfterServerUpdate()
{
	// 위치 보정 뒤 지난 이동을 재생하면 bWantsToAim이 과거 값으로 바뀐다.
	// 엔진은 웅크리기 같은 기본 값만 되돌리므로, 이 값은 직접 되돌린다.
	const bool bRealWantsToAim = bWantsToAim;
	const bool bResult = Super::ClientUpdatePositionAfterServerUpdate();
	bWantsToAim = bRealWantsToAim;
	return bResult;
}

FNetworkPredictionData_Client* UHBPlayerMovementComponent::GetPredictionData_Client() const
{
	if (!ClientPredictionData)
	{
		UHBPlayerMovementComponent* MutableThis = const_cast<UHBPlayerMovementComponent*>(this);
		MutableThis->ClientPredictionData = new FHBNetworkPredictionData_Client_Player(*this);
	}
	return ClientPredictionData;
}

void FHBSavedMove_Player::Clear()
{
	Super::Clear();
	bSavedWantsToAim = false;
}

void FHBSavedMove_Player::SetMoveFor(ACharacter* Character, float InDeltaTime, FVector const& NewAccel, FNetworkPredictionData_Client_Character& ClientData)
{
	Super::SetMoveFor(Character, InDeltaTime, NewAccel, ClientData);

	if (const UHBPlayerMovementComponent* Movement = Cast<UHBPlayerMovementComponent>(Character->GetCharacterMovement()))
	{
		bSavedWantsToAim = Movement->WantsToAim();
	}
}

bool FHBSavedMove_Player::CanCombineWith(const FSavedMovePtr& NewMove, ACharacter* Character, float MaxDelta) const
{
	// 조준 여부가 다른 이동은 속도가 다르므로 합치지 않는다.
	if (bSavedWantsToAim != static_cast<const FHBSavedMove_Player*>(NewMove.Get())->bSavedWantsToAim)
	{
		return false;
	}
	return Super::CanCombineWith(NewMove, Character, MaxDelta);
}

uint8 FHBSavedMove_Player::GetCompressedFlags() const
{
	uint8 Flags = Super::GetCompressedFlags();
	if (bSavedWantsToAim)
	{
		Flags |= FLAG_Custom_0;
	}
	return Flags;
}

FHBNetworkPredictionData_Client_Player::FHBNetworkPredictionData_Client_Player(const UCharacterMovementComponent& ClientMovement)
	: Super(ClientMovement)
{
}

FSavedMovePtr FHBNetworkPredictionData_Client_Player::AllocateNewMove()
{
	return FSavedMovePtr(new FHBSavedMove_Player());
}
```

### 4.4 HBPlayerCharacter에서 바꿀 것

**헤더**

- 생성자를 `AHBPlayerCharacter(const FObjectInitializer& ObjectInitializer);`로 바꾼다.
- `Server_SetAiming` 선언을 지운다.
- `SetAiming`을 `private`에서 `public`으로 옮긴다. 서버의 이동 컴포넌트가 부르기 때문이다.

**cpp**

`#include "Player/HBPlayerMovementComponent.h"`를 추가하고 아래를 바꾼다.

```cpp
// 생성자 첫 부분. 본문은 그대로 둔다.
AHBPlayerCharacter::AHBPlayerCharacter(const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer.SetDefaultSubobjectClass<UHBPlayerMovementComponent>(ACharacter::CharacterMovementComponentName))
```

```cpp
// ApplyPlayerStats: MaxWalkSpeed를 넣는 줄 바로 아래에 추가
	if (UHBPlayerMovementComponent* Movement = Cast<UHBPlayerMovementComponent>(GetCharacterMovement()))
	{
		Movement->AimSpeedMultiplier = PlayerStats->ADSSpeedMultiplier;
	}
```

```cpp
// SetAiming 전체를 교체하고, Server_SetAiming_Implementation은 지운다
void AHBPlayerCharacter::SetAiming(bool bNewIsAiming)
{
	if (bIsAiming == bNewIsAiming)
	{
		return;
	}

	bIsAiming = bNewIsAiming;

	// 본인 클라이언트에서는 이 값이 다음 이동에 실려 서버로 간다.
	if (UHBPlayerMovementComponent* Movement = Cast<UHBPlayerMovementComponent>(GetCharacterMovement()))
	{
		Movement->SetWantsToAim(bNewIsAiming);
	}

	// 호스트와 본인 클라이언트는 이 값을 복제받지 않으므로 직접 부른다.
	OnRep_IsAiming();
}
```

### 4.5 동작 설명

1. 클라이언트가 조준하면 `bWantsToAim`이 켜지고, 그 프레임의 이동 기록에 `FLAG_Custom_0`으로 들어간다.
2. 서버는 그 이동을 계산하기 직전에 `UpdateFromCompressedFlags`에서 같은 값을 읽는다. 그래서 양쪽이 같은 이동을 같은 속도로 계산한다.
3. 서버는 값이 바뀌었으면 캐릭터의 `SetAiming`을 불러 `bIsAiming`을 바꾸고, 이 값이 다른 클라이언트에 복제된다.

**`ClientUpdatePositionAfterServerUpdate`를 덮어쓴 이유.** 서버가 위치를 보정하면 클라이언트는 아직 확인받지 못한 이동을 다시 재생하고, 이때 `bWantsToAim`도 과거 값으로 바뀐다. 엔진은 재생이 끝나면 웅크리기(`bWantsToCrouch`)는 되돌리지만 직접 추가한 값은 되돌리지 않는다. 그대로 두면 보정이 일어난 순간 누른 조준이 이동 속도에 반영되지 않을 수 있다.

4주차 질주는 `FLAG_Custom_1`로 같은 자리에 추가한다.

**주의.** 생성자를 바꾸면 이동 컴포넌트의 클래스가 달라진다. 빌드한 뒤 `BP_HBPlayerCharacter`를 열어 메시, 애님 BP, `PlayerStats`, `InputConfig`가 그대로인지 확인한다.

## 5. Combat 연결 (F, 안건 2 뒤)

**인터페이스는 초안이다.** 이름과 함수는 Core, Combat과 합의한 뒤 바꾼다. `Interfaces/`는 Core 폴더이므로 파일을 누가 추가할지도 먼저 정한다.

### 5.1 Interfaces/HBAimProvider.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/Interface.h"
#include "HBAimProvider.generated.h"

UINTERFACE(MinimalAPI, meta = (CannotImplementInterfaceInBlueprint))
class UHBAimProvider : public UInterface
{
	GENERATED_BODY()
};

/** 조준 정보를 주는 쪽. Player 캐릭터가 구현하고 Combat이 읽는다. */
class BOSSRUSH_API IHBAimProvider
{
	GENERATED_BODY()

public:
	virtual bool IsAiming() const = 0;

	/** 화면 중앙이 가리키는 지점. 본인 클라이언트에서만 정확하다. */
	virtual FVector GetAimPoint() const = 0;
};
```

### 5.2 Interfaces/HBWeaponHandler.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/Interface.h"
#include "HBWeaponHandler.generated.h"

UINTERFACE(MinimalAPI, meta = (CannotImplementInterfaceInBlueprint))
class UHBWeaponHandler : public UInterface
{
	GENERATED_BODY()
};

/** 무기 입력을 받는 쪽. Combat의 무기 컴포넌트가 구현하고 Player가 입력을 넘긴다. 본인 클라이언트에서 부른다. */
class BOSSRUSH_API IHBWeaponHandler
{
	GENERATED_BODY()

public:
	virtual void StartFire() = 0;
	virtual void StopFire() = 0;
	virtual void Reload() = 0;
	virtual bool IsReloading() const = 0;
};
```

`.cpp`는 각각 자기 헤더를 include하는 한 줄이다.

### 5.3 HBPlayerCharacter에서 바꿀 것

**헤더**: `#include "Interfaces/HBAimProvider.h"`를 추가하고 (`.generated.h`보다 위) 아래를 바꾼다.

```cpp
class BOSSRUSH_API AHBPlayerCharacter : public AHBCharacterBase, public IHBAimProvider
```

```cpp
	UFUNCTION(BlueprintPure, Category = "Aim")
	virtual bool IsAiming() const override { return bIsAiming; }

	UFUNCTION(BlueprintPure, Category = "Aim")
	virtual FVector GetAimPoint() const override;
```

```cpp
	// private, Input_AimCompleted 아래
	void Input_FireStarted();
	void Input_FireCompleted();
	void Input_Reload();
```

**cpp**: `#include "Interfaces/HBWeaponHandler.h"`를 추가한다.

```cpp
	// SetupPlayerInputComponent, 조준 바인딩 아래
	// 사격
	if (InputConfig->FireAction)
	{
		Input->BindAction(InputConfig->FireAction, ETriggerEvent::Started, this, &ThisClass::Input_FireStarted);
		Input->BindAction(InputConfig->FireAction, ETriggerEvent::Completed, this, &ThisClass::Input_FireCompleted);
		Input->BindAction(InputConfig->FireAction, ETriggerEvent::Canceled, this, &ThisClass::Input_FireCompleted);
	}

	// 재장전
	if (InputConfig->ReloadAction)
	{
		Input->BindAction(InputConfig->ReloadAction, ETriggerEvent::Started, this, &ThisClass::Input_Reload);
	}
```

```cpp
void AHBPlayerCharacter::Input_FireStarted()
{
	if (IHBWeaponHandler* WeaponHandler = FindComponentByInterface<IHBWeaponHandler>())
	{
		WeaponHandler->StartFire();
	}
}

void AHBPlayerCharacter::Input_FireCompleted()
{
	if (IHBWeaponHandler* WeaponHandler = FindComponentByInterface<IHBWeaponHandler>())
	{
		WeaponHandler->StopFire();
	}
}

void AHBPlayerCharacter::Input_Reload()
{
	if (IHBWeaponHandler* WeaponHandler = FindComponentByInterface<IHBWeaponHandler>())
	{
		WeaponHandler->Reload();
	}
}
```

무기 컴포넌트가 캐릭터에 붙어 있다고 가정했다. 무기 컴포넌트가 없으면 아무 일도 하지 않는다. `IHBWeaponHandler`를 구현한 컴포넌트가 아직 없어서 실제 호출은 확인하지 못했다.

## 6. 체력 0 연결 (G, 안건 4 뒤)

```cpp
	// 헤더 private
	// 체력이 0이 됨 (서버). 다운 판정은 GameMode가 한다.
	UFUNCTION()
	void HandleHealthDepleted(const FHBDamageInfo& LastDamage);
```

cpp에 `#include "Core/HBGameMode.h"`를 추가한다.

```cpp
	// BeginPlay의 HasAuthority() 블록, SetHealth 아래
		HealthComponent->OnHealthDepleted.AddUniqueDynamic(this, &ThisClass::HandleHealthDepleted);
```

```cpp
void AHBPlayerCharacter::HandleHealthDepleted(const FHBDamageInfo& LastDamage)
{
	if (AHBGameMode* GameMode = GetWorld()->GetAuthGameMode<AHBGameMode>())
	{
		GameMode->HandlePlayerHealthDepleted(GetController());
	}
}
```

지금 Develop에서는 `UHBHealthComponent::ApplyDamage`와 `HandlePlayerHealthDepleted`가 모두 TODO라서 넣어도 아무 일도 일어나지 않는다.

## 7. 적용 순서

1. `feature/Player/camera-aim` 브랜치에서 3절을 적용한다. 에디터를 닫고 빌드한다 (헤더가 바뀌므로 Live Coding을 쓰지 않는다).
2. 에디터에서 `IA_Aim`(Digital bool)을 만들고 `IMC_Default`에 마우스 오른쪽 버튼을 추가한다. `DA_PlayerInput`의 `AimAction`에 `/Game/Player/Input/IA_Aim`을 연결한다.
3. `BP_HBPlayerCharacter`를 열어 Capsule Component와 Mesh의 Collision에서 **Camera가 Ignore**인지 확인한다. 블루프린트에서 충돌 설정을 바꾼 적이 있으면 코드 값 대신 블루프린트 값이 쓰인다.
4. 8절의 C, D 항목을 확인하고 커밋한다.
5. 안건이 풀리는 대로 4절, 5절, 6절을 하나씩 적용하고 따로 커밋한다. 새 파일을 추가하면 `.uproject` 우클릭 → Generate Visual Studio project files를 먼저 한다.

## 8. 확인 항목

**혼자 PIE (C, D)**

- [ ] 우클릭하는 동안 줌인되고, 떼면 부드럽게 돌아온다.
- [ ] 조준 중 캐릭터가 카메라 방향을 보고, 떼면 이동 방향을 본다.
- [ ] 벽과 모서리에서 카메라가 벽을 뚫지 않는다.
- [ ] 콘솔 `hb.Player.DrawAimPoint 1`: 빨간 구가 화면 중앙에 있고, 카메라와 캐릭터 사이의 물체에 붙지 않는다.
- [ ] `DA_Player_Default`의 `ADSFOV`를 바꾸면 줌이 따라 바뀐다 (확인 후 65로 되돌린다).

**2인 리슨 서버 PIE (C, D)**

- [ ] 호스트와 클라이언트 양쪽에서, 상대가 조준하면 몸이 조준 방향을 본다.
- [ ] 상대가 조준해도 내 카메라는 바뀌지 않는다.
- [ ] 동료가 카메라와 내 캐릭터 사이를 지나가도 카메라가 튀지 않는다.

**4절 적용 뒤 (E)**

- [ ] 조준하며 걸을 때 속도가 270이다 (콘솔 `showdebug movement` 또는 로그).
- [ ] `NetEmulation.PktLag 100`에서 조준을 반복해도 클라이언트 위치가 튀지 않는다.
- [ ] 클라이언트가 조준하면 다른 화면에서도 조준 상태가 보인다 (RPC를 지운 뒤에도 동작하는지).
