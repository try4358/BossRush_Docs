# Player 파트(Part 2) 클래스 구성 코드

작성일: 2026-12-07 (월) · 담당: Part 2 Player · 작업 ID: 0-2 (`Player_파트_작업_일정.md`)

`Player_클래스_구성_설계.md`의 클래스를 실제 코드로 풀어 쓴 문서다. 1~3단계(v0.1)에서 이 코드를 `Source/BossRush/Player/`에 옮겨 넣고 단계별로 채운다.

## 1. 이 코드의 상태

- **컴파일하지 않았다.** Core의 `Types/`, `Interfaces/`, `Core/`가 아직 Develop에 없어서 빌드할 수 없다. UE 5.5 API 기준으로 썼지만 첫 빌드에서 고칠 곳이 나올 수 있다.
- **Core 클래스의 이름과 시그니처는 가정이다.** System Spec 4.4와 5장, 코어 시스템 규칙 5장에 적힌 이름을 썼다. 코드에서 `[Core 가정]` 주석이 붙은 줄이 해당한다.
- **수치는 코드에 없다.** 모두 `DA_Player_Default`에서 읽는다. 예외는 9.2에 적었다.

### Core 가정 목록

| 가정 | 쓰는 곳 | 다르면 |
|---|---|---|
| `AHBCharacterBase`가 `FObjectInitializer`를 받는 생성자를 갖는다 | 이동 컴포넌트 교체 | Core에 생성자 추가를 요청한다. 없으면 커스텀 이동 컴포넌트를 쓸 수 없다 |
| `AHBPlayerState::GetLifeState()`, `OnLifeStateChanged(AHBPlayerState*, EHBPlayerLifeState)` | 다운 반응 | 이름만 맞춘다 |
| `EHBPlayerLifeState`가 `uint8` 기반이고 `Alive`, `Downed`, `Dead`를 갖는다 | 다운 반응 | 이름만 맞춘다 |
| `AHBPlayerController::RequestInteract(AActor*)` | 상호작용 | 이름만 맞춘다 |
| `UHBHealthComponent`에 최대 체력을 넣는 서버 전용 함수가 있다 | 체력 초기화 | 함수 이름을 확인해 주석을 푼다 |
| `AHBCharacterBase`가 `IGameplayTagAssetInterface`를 구현하지 않는다 | 상태 태그 | 이미 구현했으면 캐릭터의 태그 컨테이너를 지우고 부모 것을 쓴다 |

## 2. 파일 목록

| 파일 | 내용 | 관련 작업 ID |
|---|---|---|
| `Player/HBPlayerTags.h/.cpp` | `State.Player.*` 네이티브 태그 | 1-6, 2-3 |
| `Player/HBPlayerStatsDataAsset.h/.cpp` | 기동·카메라 수치 | 1-1 |
| `Player/HBPlayerInputConfig.h/.cpp` | 입력 에셋 참조 | 1-3 |
| `Player/HBPlayerMovementComponent.h/.cpp` | 질주·조준·다운 속도와 예측 | 1-4, 1-6, 2-2 |
| `Player/HBPlayerCameraComponent.h/.cpp` | 카메라 보간, 화면 중앙 트레이스 | 1-5, 2-1, 2-6 |
| `Player/HBPlayerCharacter.h/.cpp` | 조립, 입력, 상태 복제 | 1-2, 1-3, 2-3, 2-7, 3-1, 3-3 |
| `Player/HBPlayerAnimInstance.h/.cpp` | 애니메이션 변수 캐시 | 2-4, 2-5, 3-1, 3-2 |
| `Interfaces/HBAimProvider.h` | Combat이 조준 정보를 읽는 인터페이스 | **Core에 요청** |
| `Interfaces/HBWeaponHandler.h` | Player가 무기에 입력을 넘기는 인터페이스 | **Core에 요청** |

## 3. Core에 요청할 인터페이스 (초안)

작업 규칙상 다른 파트 클래스를 직접 `#include`할 수 없다. Player와 Combat이 서로의 헤더 없이 호출하려면 `Interfaces/`에 아래 두 개가 필요하다. 둘 다 헤더만 있으면 된다.

### 3.1 Interfaces/HBAimProvider.h

플레이어 캐릭터가 구현하고 Combat이 호출한다.

```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/Interface.h"
#include "HBAimProvider.generated.h"

DECLARE_MULTICAST_DELEGATE_OneParam(FHBAimStateChangedNative, bool /*bIsAiming*/);

UINTERFACE(MinimalAPI, meta = (CannotImplementInterfaceInBlueprint))
class UHBAimProvider : public UInterface
{
	GENERATED_BODY()
};

class BOSSRUSH_API IHBAimProvider
{
	GENERATED_BODY()

public:
	// 카메라에서 화면 중앙으로 쏜 1차 트레이스의 조준점. 맞은 것이 없으면 끝점을 넣고 false를 반환
	virtual bool GetAimPoint(FVector& OutAimPoint) const = 0;

	virtual bool IsAiming() const = 0;

	// 탄퍼짐 계산용
	virtual bool IsMoving() const = 0;

	// 반동을 시점에 더한다. 양수 Pitch는 위, 양수 Yaw는 오른쪽 (도)
	virtual void AddRecoil(float PitchDegrees, float YawDegrees) = 0;

	// 조준 상태가 바뀔 때 방송. UWeaponComponent가 받아 FOnAimStateChanged로 다시 방송한다
	virtual FHBAimStateChangedNative& GetAimStateChangedDelegate() = 0;
};
```

### 3.2 Interfaces/HBWeaponHandler.h

`UWeaponComponent`(Combat)가 구현하고 플레이어 캐릭터가 호출한다. 함수 이름은 System Spec 4.4와 같다.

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

class BOSSRUSH_API IHBWeaponHandler
{
	GENERATED_BODY()

public:
	virtual void StartFire() = 0;
	virtual void StopFire() = 0;
	virtual void Reload() = 0;

	// AnimInstance의 bIsReloading이 읽는다
	virtual bool IsReloading() const = 0;
};
```

## 4. 상태 태그

### 4.1 Player/HBPlayerTags.h

```cpp
#pragma once

#include "NativeGameplayTags.h"

// 코어 시스템 규칙 5장의 플레이어 상태 태그.
// 네이티브 태그라 DefaultEngine.ini나 태그 ini를 고치지 않아도 등록된다.
// Core가 Types/에 같은 태그를 정의하면 이 파일을 지우고 그쪽을 쓴다.
namespace HBPlayerTags
{
	BOSSRUSH_API UE_DECLARE_GAMEPLAY_TAG_EXTERN(State_Aiming);
	BOSSRUSH_API UE_DECLARE_GAMEPLAY_TAG_EXTERN(State_Sprinting);
	BOSSRUSH_API UE_DECLARE_GAMEPLAY_TAG_EXTERN(State_Downed);
	BOSSRUSH_API UE_DECLARE_GAMEPLAY_TAG_EXTERN(State_Reviving);
}
```

### 4.2 Player/HBPlayerTags.cpp

```cpp
#include "Player/HBPlayerTags.h"

namespace HBPlayerTags
{
	UE_DEFINE_GAMEPLAY_TAG(State_Aiming, "State.Player.Aiming");
	UE_DEFINE_GAMEPLAY_TAG(State_Sprinting, "State.Player.Sprinting");
	UE_DEFINE_GAMEPLAY_TAG(State_Downed, "State.Player.Downed");
	UE_DEFINE_GAMEPLAY_TAG(State_Reviving, "State.Player.Reviving");
}
```

## 5. 데이터 에셋

### 5.1 Player/HBPlayerStatsDataAsset.h

기본값은 데이터 명세 2.1과 같다.

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "HBPlayerStatsDataAsset.generated.h"

// 플레이어 기동과 카메라 값 (DA_Player_Default). 런타임에 바꾸지 않는다.
UCLASS(BlueprintType)
class BOSSRUSH_API UHBPlayerStatsDataAsset : public UPrimaryDataAsset
{
	GENERATED_BODY()

public:
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Stats", meta = (ClampMin = "1.0"))
	float MaxHP = 100.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0"))
	float WalkSpeed = 450.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0"))
	float SprintSpeed = 650.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0", ClampMax = "1.0"))
	float ADSSpeedMultiplier = 0.6f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "0.0"))
	float DownedCrawlSpeed = 120.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera")
	float HipArmLength = 300.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera")
	float ADSArmLength = 120.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera")
	FVector HipSocketOffset = FVector(0.0f, 60.0f, 20.0f);

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera")
	FVector ADSSocketOffset = FVector(0.0f, 45.0f, 15.0f);

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "5.0", ClampMax = "170.0"))
	float HipFOV = 90.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "5.0", ClampMax = "170.0"))
	float ADSFOV = 65.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Camera", meta = (ClampMin = "0.0"))
	float CameraInterpSpeed = 12.0f;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Aim", meta = (ClampMin = "0.0"))
	float CrosshairTraceDistance = 10000.0f;
};
```

`HBPlayerStatsDataAsset.cpp`에는 `#include "Player/HBPlayerStatsDataAsset.h"` 한 줄만 둔다.

### 5.2 Player/HBPlayerInputConfig.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "HBPlayerInputConfig.generated.h"

class UInputAction;
class UInputMappingContext;

// 입력 에셋 참조 (DA_PlayerInput). 액션 이름은 System Spec 4.3과 같다.
UCLASS(BlueprintType)
class BOSSRUSH_API UHBPlayerInputConfig : public UDataAsset
{
	GENERATED_BODY()

public:
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputMappingContext> DefaultMappingContext;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> MoveAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> LookAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> SprintAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> JumpAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> AimAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> FireAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> ReloadAction;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
	TObjectPtr<UInputAction> InteractAction;
};
```

`HBPlayerInputConfig.cpp`에는 `#include "Player/HBPlayerInputConfig.h"` 한 줄만 둔다.

## 6. 이동 컴포넌트

질주와 조준 요청을 이동 예측에 실어 서버로 보낸다. 서버와 클라이언트가 같은 플래그로 같은 속도를 계산하므로 질주 시작과 끝에 위치 보정이 생기지 않는다.

### 6.1 Player/HBPlayerMovementComponent.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "HBPlayerMovementComponent.generated.h"

class UHBPlayerStatsDataAsset;

UCLASS()
class BOSSRUSH_API UHBPlayerMovementComponent : public UCharacterMovementComponent
{
	GENERATED_BODY()

public:
	void SetStats(const UHBPlayerStatsDataAsset* InStats);

	// 로컬 입력이 세우는 요청. 서버에는 이동 플래그로 전달된다.
	void SetWantsToSprint(bool bNewWantsToSprint);
	void SetWantsToAim(bool bNewWantsToAim);

	// 생존 상태에서 파생. 모든 머신에서 호출한다.
	void SetDowned(bool bNewDowned);

	bool WantsToSprint() const { return bWantsToSprint; }
	bool WantsToAim() const { return bWantsToAim; }
	bool IsDowned() const { return bIsDowned; }

	// 실제로 적용 중인 상태
	bool IsAimingActive() const;
	bool IsSprinting() const;

	virtual float GetMaxSpeed() const override;
	virtual bool CanAttemptJump() const override;
	virtual FNetworkPredictionData_Client* GetPredictionData_Client() const override;

protected:
	virtual void UpdateFromCompressedFlags(uint8 Flags) override;
	virtual void OnMovementUpdated(float DeltaSeconds, const FVector& OldLocation, const FVector& OldVelocity) override;

private:
	UPROPERTY(Transient)
	TObjectPtr<const UHBPlayerStatsDataAsset> Stats;

	uint8 bWantsToSprint : 1;
	uint8 bWantsToAim : 1;
	uint8 bIsDowned : 1;
};
```

### 6.2 Player/HBPlayerMovementComponent.cpp

```cpp
#include "Player/HBPlayerMovementComponent.h"

#include "GameFramework/Character.h"
#include "Player/HBPlayerCharacter.h"
#include "Player/HBPlayerStatsDataAsset.h"

namespace
{
	// FLAG_Custom_0 = 질주, FLAG_Custom_1 = 조준
	class FSavedMove_HBPlayer : public FSavedMove_Character
	{
	public:
		typedef FSavedMove_Character Super;

		uint8 bSavedWantsToSprint : 1;
		uint8 bSavedWantsToAim : 1;

		virtual void Clear() override
		{
			Super::Clear();
			bSavedWantsToSprint = false;
			bSavedWantsToAim = false;
		}

		virtual uint8 GetCompressedFlags() const override
		{
			uint8 Result = Super::GetCompressedFlags();
			if (bSavedWantsToSprint)
			{
				Result |= FLAG_Custom_0;
			}
			if (bSavedWantsToAim)
			{
				Result |= FLAG_Custom_1;
			}
			return Result;
		}

		// 플래그가 다른 이동은 합치지 않는다
		virtual bool CanCombineWith(const FSavedMovePtr& NewMove, ACharacter* InCharacter, float MaxDelta) const override
		{
			const FSavedMove_HBPlayer* Other = static_cast<const FSavedMove_HBPlayer*>(NewMove.Get());
			if (bSavedWantsToSprint != Other->bSavedWantsToSprint || bSavedWantsToAim != Other->bSavedWantsToAim)
			{
				return false;
			}
			return Super::CanCombineWith(NewMove, InCharacter, MaxDelta);
		}

		// 이동을 저장할 때 현재 요청을 같이 저장
		virtual void SetMoveFor(ACharacter* C, float InDeltaTime, FVector const& NewAccel, FNetworkPredictionData_Client_Character& ClientData) override
		{
			Super::SetMoveFor(C, InDeltaTime, NewAccel, ClientData);

			if (const UHBPlayerMovementComponent* Movement = Cast<UHBPlayerMovementComponent>(C->GetCharacterMovement()))
			{
				bSavedWantsToSprint = Movement->WantsToSprint();
				bSavedWantsToAim = Movement->WantsToAim();
			}
		}

		// 서버 보정 뒤 이동을 다시 재생할 때 요청을 되돌림
		virtual void PrepMoveFor(ACharacter* C) override
		{
			Super::PrepMoveFor(C);

			if (UHBPlayerMovementComponent* Movement = Cast<UHBPlayerMovementComponent>(C->GetCharacterMovement()))
			{
				Movement->SetWantsToSprint(bSavedWantsToSprint);
				Movement->SetWantsToAim(bSavedWantsToAim);
			}
		}
	};

	class FNetworkPredictionData_Client_HBPlayer : public FNetworkPredictionData_Client_Character
	{
	public:
		explicit FNetworkPredictionData_Client_HBPlayer(const UCharacterMovementComponent& ClientMovement)
			: FNetworkPredictionData_Client_Character(ClientMovement)
		{
		}

		virtual FSavedMovePtr AllocateNewMove() override
		{
			return FSavedMovePtr(new FSavedMove_HBPlayer());
		}
	};
}

void UHBPlayerMovementComponent::SetStats(const UHBPlayerStatsDataAsset* InStats)
{
	Stats = InStats;
}

void UHBPlayerMovementComponent::SetWantsToSprint(bool bNewWantsToSprint)
{
	bWantsToSprint = bNewWantsToSprint;
}

void UHBPlayerMovementComponent::SetWantsToAim(bool bNewWantsToAim)
{
	bWantsToAim = bNewWantsToAim;
}

void UHBPlayerMovementComponent::SetDowned(bool bNewDowned)
{
	bIsDowned = bNewDowned;
}

bool UHBPlayerMovementComponent::IsAimingActive() const
{
	return bWantsToAim && !bIsDowned;
}

bool UHBPlayerMovementComponent::IsSprinting() const
{
	// 평상시에는 캐릭터가 이동 방향으로 돌기 때문에 방향 제한은 두지 않는다
	return bWantsToSprint && !bWantsToAim && !bIsDowned && !GetCurrentAcceleration().IsNearlyZero();
}

float UHBPlayerMovementComponent::GetMaxSpeed() const
{
	if (!Stats || !(IsMovingOnGround() || IsFalling()))
	{
		return Super::GetMaxSpeed();
	}

	// 우선순위: 다운 > 조준 > 질주 > 걷기
	if (bIsDowned)
	{
		return Stats->DownedCrawlSpeed;
	}
	if (bWantsToAim)
	{
		return Stats->WalkSpeed * Stats->ADSSpeedMultiplier;
	}
	if (IsSprinting())
	{
		return Stats->SprintSpeed;
	}
	return Stats->WalkSpeed;
}

bool UHBPlayerMovementComponent::CanAttemptJump() const
{
	return !bIsDowned && Super::CanAttemptJump();
}

FNetworkPredictionData_Client* UHBPlayerMovementComponent::GetPredictionData_Client() const
{
	if (ClientPredictionData == nullptr)
	{
		UHBPlayerMovementComponent* MutableThis = const_cast<UHBPlayerMovementComponent*>(this);
		MutableThis->ClientPredictionData = new FNetworkPredictionData_Client_HBPlayer(*this);
	}
	return ClientPredictionData;
}

void UHBPlayerMovementComponent::UpdateFromCompressedFlags(uint8 Flags)
{
	Super::UpdateFromCompressedFlags(Flags);

	// 서버가 클라이언트의 요청을 받는 곳
	bWantsToSprint = (Flags & FSavedMove_Character::FLAG_Custom_0) != 0;
	bWantsToAim = (Flags & FSavedMove_Character::FLAG_Custom_1) != 0;
}

void UHBPlayerMovementComponent::OnMovementUpdated(float DeltaSeconds, const FVector& OldLocation, const FVector& OldVelocity)
{
	Super::OnMovementUpdated(DeltaSeconds, OldLocation, OldVelocity);

	// 다른 플레이어의 캐릭터는 복제된 값을 쓰고, 보정 재생 중에는 상태를 건드리지 않는다
	if (!CharacterOwner || CharacterOwner->GetLocalRole() == ROLE_SimulatedProxy || CharacterOwner->bClientUpdating)
	{
		return;
	}

	// 서버에서는 복제 변수를 갱신하고, 본인 클라이언트에서는 예측값으로 바로 반영한다
	if (AHBPlayerCharacter* PlayerCharacter = Cast<AHBPlayerCharacter>(CharacterOwner))
	{
		PlayerCharacter->SyncMovementState(IsAimingActive(), IsSprinting());
	}
}
```

- **다운 상태는 이동 플래그로 보내지 않는다.** 서버가 정하고 `LifeState` 복제로 전달되는 값이다. 본인 클라이언트는 복제가 도착할 때까지 잠깐 이전 속도로 예측하므로 다운 순간에 위치 보정이 한 번 생길 수 있다.
- **조준 요청이 다운 중에 들어와도 무시된다.** `IsAimingActive()`가 서버의 다운 상태를 같이 본다.

## 7. 카메라 컴포넌트

### 7.1 Player/HBPlayerCameraComponent.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "HBPlayerCameraComponent.generated.h"

class UCameraComponent;
class USpringArmComponent;
class UHBPlayerStatsDataAsset;

// 스프링암과 카메라를 Hip ↔ ADS로 보간하고, 화면 중앙 트레이스를 제공한다.
UCLASS(ClassGroup = (Player), meta = (BlueprintSpawnableComponent))
class BOSSRUSH_API UHBPlayerCameraComponent : public UActorComponent
{
	GENERATED_BODY()

public:
	UHBPlayerCameraComponent();

	// 캐릭터가 BeginPlay에서 호출. 평상시 값으로 바로 맞춘다.
	void Initialize(USpringArmComponent* InSpringArm, UCameraComponent* InCamera, const UHBPlayerStatsDataAsset* InStats);

	// 로컬 플레이어의 캐릭터만 보간을 돌린다
	void SetLocalViewEnabled(bool bEnabled);

	void SetAiming(bool bNewAiming);

	// 화면 중앙으로 CrosshairTraceDistance만큼 트레이스. 맞은 것이 없으면 끝점을 넣고 false 반환
	bool TraceAimPoint(FVector& OutPoint) const;

	// 화면 중앙으로 Distance만큼 트레이스
	bool TraceFromCamera(float Distance, ECollisionChannel Channel, FHitResult& OutHit) const;

	virtual void TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction) override;

protected:
	// 조준점 트레이스 채널. Core가 Weapon 채널을 등록하면 BP에서 그 채널로 바꾼다.
	UPROPERTY(EditDefaultsOnly, Category = "Aim")
	TEnumAsByte<ECollisionChannel> AimTraceChannel = ECC_Visibility;

private:
	void GetTraceSegment(float Distance, FVector& OutStart, FVector& OutEnd) const;

	UPROPERTY(Transient)
	TObjectPtr<USpringArmComponent> SpringArm;

	UPROPERTY(Transient)
	TObjectPtr<UCameraComponent> Camera;

	UPROPERTY(Transient)
	TObjectPtr<const UHBPlayerStatsDataAsset> Stats;

	bool bAiming = false;
};
```

### 7.2 Player/HBPlayerCameraComponent.cpp

```cpp
#include "Player/HBPlayerCameraComponent.h"

#include "Camera/CameraComponent.h"
#include "Engine/World.h"
#include "GameFramework/SpringArmComponent.h"
#include "Player/HBPlayerStatsDataAsset.h"

UHBPlayerCameraComponent::UHBPlayerCameraComponent()
{
	PrimaryComponentTick.bCanEverTick = true;
	PrimaryComponentTick.bStartWithTickEnabled = false;
}

void UHBPlayerCameraComponent::Initialize(USpringArmComponent* InSpringArm, UCameraComponent* InCamera, const UHBPlayerStatsDataAsset* InStats)
{
	SpringArm = InSpringArm;
	Camera = InCamera;
	Stats = InStats;

	if (SpringArm && Camera && Stats)
	{
		SpringArm->TargetArmLength = Stats->HipArmLength;
		SpringArm->SocketOffset = Stats->HipSocketOffset;
		Camera->SetFieldOfView(Stats->HipFOV);
	}
}

void UHBPlayerCameraComponent::SetLocalViewEnabled(bool bEnabled)
{
	SetComponentTickEnabled(bEnabled);
}

void UHBPlayerCameraComponent::SetAiming(bool bNewAiming)
{
	bAiming = bNewAiming;
}

void UHBPlayerCameraComponent::TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)
{
	Super::TickComponent(DeltaTime, TickType, ThisTickFunction);

	if (!SpringArm || !Camera || !Stats)
	{
		return;
	}

	const float TargetArmLength = bAiming ? Stats->ADSArmLength : Stats->HipArmLength;
	const FVector TargetOffset = bAiming ? Stats->ADSSocketOffset : Stats->HipSocketOffset;
	const float TargetFOV = bAiming ? Stats->ADSFOV : Stats->HipFOV;
	const float Speed = Stats->CameraInterpSpeed;

	SpringArm->TargetArmLength = FMath::FInterpTo(SpringArm->TargetArmLength, TargetArmLength, DeltaTime, Speed);
	SpringArm->SocketOffset = FMath::VInterpTo(SpringArm->SocketOffset, TargetOffset, DeltaTime, Speed);
	Camera->SetFieldOfView(FMath::FInterpTo(Camera->FieldOfView, TargetFOV, DeltaTime, Speed));
}

void UHBPlayerCameraComponent::GetTraceSegment(float Distance, FVector& OutStart, FVector& OutEnd) const
{
	const FVector CameraLocation = Camera->GetComponentLocation();
	const FVector Direction = Camera->GetForwardVector();

	// 카메라와 캐릭터 사이에 낀 물체를 조준점으로 잡지 않도록,
	// 시선 위에서 캐릭터와 가장 가까운 지점부터 트레이스한다.
	const float Advance = FMath::Max(0.0f, FVector::DotProduct(GetOwner()->GetActorLocation() - CameraLocation, Direction));

	OutStart = CameraLocation + Direction * Advance;
	OutEnd = OutStart + Direction * Distance;
}

bool UHBPlayerCameraComponent::TraceFromCamera(float Distance, ECollisionChannel Channel, FHitResult& OutHit) const
{
	if (!Camera || !GetWorld())
	{
		return false;
	}

	FVector Start;
	FVector End;
	GetTraceSegment(Distance, Start, End);

	FCollisionQueryParams Params(SCENE_QUERY_STAT(HBPlayerCameraTrace), /*bTraceComplex=*/ false, GetOwner());
	return GetWorld()->LineTraceSingleByChannel(OutHit, Start, End, Channel, Params);
}

bool UHBPlayerCameraComponent::TraceAimPoint(FVector& OutPoint) const
{
	if (!Camera || !Stats)
	{
		OutPoint = FVector::ZeroVector;
		return false;
	}

	FVector Start;
	FVector End;
	GetTraceSegment(Stats->CrosshairTraceDistance, Start, End);

	FHitResult Hit;
	const bool bHit = TraceFromCamera(Stats->CrosshairTraceDistance, AimTraceChannel, Hit);
	OutPoint = bHit ? Hit.ImpactPoint : End;
	return bHit;
}
```

벽 충돌은 스프링암의 `bDoCollisionTest`가 처리한다 (8.2의 생성자).

## 8. 플레이어 캐릭터

### 8.1 Player/HBPlayerCharacter.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Core/HBCharacterBase.h"               // [Core 가정]
#include "GameplayTagAssetInterface.h"
#include "GameplayTagContainer.h"
#include "Interfaces/HBAimProvider.h"           // 3.1
#include "HBPlayerCharacter.generated.h"

class AHBPlayerState;
class IHBWeaponHandler;
class UCameraComponent;
class UHBPlayerCameraComponent;
class UHBPlayerInputConfig;
class UHBPlayerMovementComponent;
class UHBPlayerStatsDataAsset;
class USpringArmComponent;
struct FInputActionValue;
enum class EHBPlayerLifeState : uint8;          // [Core 가정] Types/에 정의

UCLASS()
class BOSSRUSH_API AHBPlayerCharacter : public AHBCharacterBase, public IGameplayTagAssetInterface, public IHBAimProvider
{
	GENERATED_BODY()

public:
	explicit AHBPlayerCharacter(const FObjectInitializer& ObjectInitializer);

	virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

	// IHBAimProvider
	virtual bool GetAimPoint(FVector& OutAimPoint) const override;
	virtual bool IsAiming() const override { return bIsAiming; }
	virtual bool IsMoving() const override;
	virtual void AddRecoil(float PitchDegrees, float YawDegrees) override;
	virtual FHBAimStateChangedNative& GetAimStateChangedDelegate() override { return AimStateChangedDelegate; }

	// IGameplayTagAssetInterface
	virtual void GetOwnedGameplayTags(FGameplayTagContainer& TagContainer) const override;

	UFUNCTION(BlueprintPure, Category = "Player|State")
	bool IsSprinting() const { return bIsSprinting; }

	UFUNCTION(BlueprintPure, Category = "Player|State")
	bool IsDowned() const;

	bool CanAim() const { return !IsDowned(); }
	bool CanSprint() const { return !IsDowned(); }

	// 이동 컴포넌트가 이동을 처리할 때마다 호출 (서버, 본인 클라이언트)
	void SyncMovementState(bool bNewAiming, bool bNewSprinting);

protected:
	virtual void PostInitializeComponents() override;
	virtual void BeginPlay() override;
	virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;
	virtual void PawnClientRestart() override;
	virtual void PossessedBy(AController* NewController) override;
	virtual void OnRep_PlayerState() override;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<USpringArmComponent> SpringArm;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<UCameraComponent> FollowCamera;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
	TObjectPtr<UHBPlayerCameraComponent> CameraDriver;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Player|Data")
	TObjectPtr<UHBPlayerStatsDataAsset> PlayerStats;

	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Player|Data")
	TObjectPtr<UHBPlayerInputConfig> InputConfig;

	// 상호작용 대상 탐색 거리. DA_GameRules.MaxInteractDistance와 같은 값으로 둔다 (9.2).
	UPROPERTY(EditDefaultsOnly, Category = "Player|Interact", meta = (ClampMin = "0.0"))
	float InteractTraceDistance = 300.0f;

	UPROPERTY(EditDefaultsOnly, Category = "Player|Interact")
	TEnumAsByte<ECollisionChannel> InteractTraceChannel = ECC_Visibility;

private:
	// 입력
	void Input_Move(const FInputActionValue& Value);
	void Input_Look(const FInputActionValue& Value);
	void Input_JumpStarted();
	void Input_JumpCompleted();
	void Input_SprintStarted();
	void Input_SprintCompleted();
	void Input_AimStarted();
	void Input_AimCompleted();
	void Input_FireStarted();
	void Input_FireCompleted();
	void Input_Reload();
	void Input_Interact();

	// 복제
	UFUNCTION()
	void OnRep_IsAiming();

	UFUNCTION()
	void OnRep_IsSprinting();

	// 생존 상태 [Core 가정]
	void BindToPlayerState();
	void ApplyLifeState(EHBPlayerLifeState NewState);

	UFUNCTION()
	void HandleLifeStateChanged(AHBPlayerState* ChangedPlayerState, EHBPlayerLifeState NewState);

	void SetStateTag(const FGameplayTag& Tag, bool bEnabled);
	IHBWeaponHandler* GetWeaponHandler() const;

	UPROPERTY(ReplicatedUsing = OnRep_IsAiming)
	bool bIsAiming = false;

	UPROPERTY(ReplicatedUsing = OnRep_IsSprinting)
	bool bIsSprinting = false;

	// 복제하지 않는다. bIsAiming, bIsSprinting, LifeState에서 각 머신이 다시 만든다.
	FGameplayTagContainer StateTags;

	FHBAimStateChangedNative AimStateChangedDelegate;

	UPROPERTY(Transient)
	TObjectPtr<UHBPlayerMovementComponent> PlayerMovement;

	mutable TWeakObjectPtr<UActorComponent> CachedWeaponComponent;
	TWeakObjectPtr<AHBPlayerState> BoundPlayerState;
};
```

### 8.2 Player/HBPlayerCharacter.cpp

```cpp
#include "Player/HBPlayerCharacter.h"

#include "Camera/CameraComponent.h"
#include "Components/InputComponent.h"
#include "Core/HBPlayerController.h"            // [Core 가정]
#include "Core/HBPlayerState.h"                 // [Core 가정]
#include "Engine/LocalPlayer.h"
#include "EnhancedInputComponent.h"
#include "EnhancedInputSubsystems.h"
#include "GameFramework/PlayerController.h"
#include "GameFramework/SpringArmComponent.h"
#include "InputActionValue.h"
#include "Interfaces/HBWeaponHandler.h"         // 3.2
#include "Net/UnrealNetwork.h"
#include "Player/HBPlayerCameraComponent.h"
#include "Player/HBPlayerInputConfig.h"
#include "Player/HBPlayerMovementComponent.h"
#include "Player/HBPlayerStatsDataAsset.h"
#include "Player/HBPlayerTags.h"

AHBPlayerCharacter::AHBPlayerCharacter(const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer.SetDefaultSubobjectClass<UHBPlayerMovementComponent>(ACharacter::CharacterMovementComponentName))
{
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
	SpringArm->bDoCollisionTest = true;      // 벽 충돌 처리
	SpringArm->ProbeChannel = ECC_Camera;

	FollowCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FollowCamera"));
	FollowCamera->SetupAttachment(SpringArm, USpringArmComponent::SocketName);
	FollowCamera->bUsePawnControlRotation = false;

	CameraDriver = CreateDefaultSubobject<UHBPlayerCameraComponent>(TEXT("CameraDriver"));
}

void AHBPlayerCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
	Super::GetLifetimeReplicatedProps(OutLifetimeProps);

	// 본인은 예측값을 쓰므로 받지 않는다
	DOREPLIFETIME_CONDITION(AHBPlayerCharacter, bIsAiming, COND_SkipOwner);
	DOREPLIFETIME_CONDITION(AHBPlayerCharacter, bIsSprinting, COND_SkipOwner);
}

void AHBPlayerCharacter::PostInitializeComponents()
{
	Super::PostInitializeComponents();

	PlayerMovement = Cast<UHBPlayerMovementComponent>(GetCharacterMovement());
	if (ensureMsgf(PlayerMovement && PlayerStats, TEXT("%s: PlayerStats 또는 이동 컴포넌트가 없습니다."), *GetName()))
	{
		PlayerMovement->SetStats(PlayerStats);
	}
}

void AHBPlayerCharacter::BeginPlay()
{
	Super::BeginPlay();

	CameraDriver->Initialize(SpringArm, FollowCamera, PlayerStats);

	if (HasAuthority() && PlayerStats)
	{
		// [Core 가정] UHBHealthComponent에 최대 체력을 넣는 서버 전용 함수. 이름을 확인한 뒤 주석을 푼다.
		// GetHealthComponent()->InitializeHealth(PlayerStats->MaxHP);
	}

	BindToPlayerState();
}

// ---------- 입력 ----------

void AHBPlayerCharacter::PawnClientRestart()
{
	Super::PawnClientRestart();

	// 본인 클라이언트(호스트 포함)에서만 불린다. 리스폰과 맵 이동 뒤에도 다시 불린다.
	if (const APlayerController* PlayerController = Cast<APlayerController>(GetController()))
	{
		if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PlayerController->GetLocalPlayer()))
		{
			if (InputConfig && InputConfig->DefaultMappingContext)
			{
				Subsystem->RemoveMappingContext(InputConfig->DefaultMappingContext);
				Subsystem->AddMappingContext(InputConfig->DefaultMappingContext, 0);
			}
		}
	}

	CameraDriver->SetLocalViewEnabled(true);
}

void AHBPlayerCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
	Super::SetupPlayerInputComponent(PlayerInputComponent);

	UEnhancedInputComponent* Input = Cast<UEnhancedInputComponent>(PlayerInputComponent);
	if (!ensureMsgf(Input && InputConfig, TEXT("%s: EnhancedInputComponent 또는 InputConfig가 없습니다."), *GetName()))
	{
		return;
	}

	Input->BindAction(InputConfig->MoveAction, ETriggerEvent::Triggered, this, &ThisClass::Input_Move);
	Input->BindAction(InputConfig->LookAction, ETriggerEvent::Triggered, this, &ThisClass::Input_Look);

	Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Started, this, &ThisClass::Input_JumpStarted);
	Input->BindAction(InputConfig->JumpAction, ETriggerEvent::Completed, this, &ThisClass::Input_JumpCompleted);

	Input->BindAction(InputConfig->SprintAction, ETriggerEvent::Started, this, &ThisClass::Input_SprintStarted);
	Input->BindAction(InputConfig->SprintAction, ETriggerEvent::Completed, this, &ThisClass::Input_SprintCompleted);
	Input->BindAction(InputConfig->SprintAction, ETriggerEvent::Canceled, this, &ThisClass::Input_SprintCompleted);

	Input->BindAction(InputConfig->AimAction, ETriggerEvent::Started, this, &ThisClass::Input_AimStarted);
	Input->BindAction(InputConfig->AimAction, ETriggerEvent::Completed, this, &ThisClass::Input_AimCompleted);
	Input->BindAction(InputConfig->AimAction, ETriggerEvent::Canceled, this, &ThisClass::Input_AimCompleted);

	Input->BindAction(InputConfig->FireAction, ETriggerEvent::Started, this, &ThisClass::Input_FireStarted);
	Input->BindAction(InputConfig->FireAction, ETriggerEvent::Completed, this, &ThisClass::Input_FireCompleted);
	Input->BindAction(InputConfig->FireAction, ETriggerEvent::Canceled, this, &ThisClass::Input_FireCompleted);

	Input->BindAction(InputConfig->ReloadAction, ETriggerEvent::Started, this, &ThisClass::Input_Reload);
	Input->BindAction(InputConfig->InteractAction, ETriggerEvent::Started, this, &ThisClass::Input_Interact);
}

void AHBPlayerCharacter::Input_Move(const FInputActionValue& Value)
{
	const FVector2D Axis = Value.Get<FVector2D>();
	if (!Controller || Axis.IsNearlyZero())
	{
		return;
	}

	const FRotator YawRotation(0.0f, Controller->GetControlRotation().Yaw, 0.0f);
	const FRotationMatrix YawMatrix(YawRotation);

	AddMovementInput(YawMatrix.GetUnitAxis(EAxis::X), Axis.Y);   // 앞뒤
	AddMovementInput(YawMatrix.GetUnitAxis(EAxis::Y), Axis.X);   // 좌우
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
	if (!IsDowned())
	{
		Jump();
	}
}

void AHBPlayerCharacter::Input_JumpCompleted()
{
	StopJumping();
}

void AHBPlayerCharacter::Input_SprintStarted()
{
	if (PlayerMovement && CanSprint())
	{
		PlayerMovement->SetWantsToSprint(true);
	}
}

void AHBPlayerCharacter::Input_SprintCompleted()
{
	if (PlayerMovement)
	{
		PlayerMovement->SetWantsToSprint(false);
	}
}

void AHBPlayerCharacter::Input_AimStarted()
{
	if (PlayerMovement && CanAim())
	{
		PlayerMovement->SetWantsToAim(true);
	}
}

void AHBPlayerCharacter::Input_AimCompleted()
{
	if (PlayerMovement)
	{
		PlayerMovement->SetWantsToAim(false);
	}
}

void AHBPlayerCharacter::Input_FireStarted()
{
	if (IsDowned())
	{
		return;
	}
	if (IHBWeaponHandler* Weapon = GetWeaponHandler())
	{
		Weapon->StartFire();
	}
}

void AHBPlayerCharacter::Input_FireCompleted()
{
	if (IHBWeaponHandler* Weapon = GetWeaponHandler())
	{
		Weapon->StopFire();
	}
}

void AHBPlayerCharacter::Input_Reload()
{
	if (IsDowned())
	{
		return;
	}
	if (IHBWeaponHandler* Weapon = GetWeaponHandler())
	{
		Weapon->Reload();
	}
}

void AHBPlayerCharacter::Input_Interact()
{
	// 화면 중앙 트레이스로 대상을 찾는다. 거리와 상태는 서버가 다시 확인한다.
	FHitResult Hit;
	if (!CameraDriver->TraceFromCamera(InteractTraceDistance, InteractTraceChannel, Hit) || !Hit.GetActor())
	{
		return;
	}

	// [Core 가정] System Spec 4.4
	if (AHBPlayerController* PlayerController = Cast<AHBPlayerController>(GetController()))
	{
		PlayerController->RequestInteract(Hit.GetActor());
	}
}

// ---------- 조준·질주 상태 ----------

void AHBPlayerCharacter::SyncMovementState(bool bNewAiming, bool bNewSprinting)
{
	// 서버에서는 값을 바꾼 뒤 OnRep을 직접 불러 호스트 화면도 갱신한다.
	// 본인 클라이언트에서는 예측값으로 같은 경로를 탄다.
	if (bIsAiming != bNewAiming)
	{
		bIsAiming = bNewAiming;
		OnRep_IsAiming();
	}
	if (bIsSprinting != bNewSprinting)
	{
		bIsSprinting = bNewSprinting;
		OnRep_IsSprinting();
	}
}

void AHBPlayerCharacter::OnRep_IsAiming()
{
	// 조준 중에는 캐릭터가 카메라 방향을 본다
	bUseControllerRotationYaw = bIsAiming;
	GetCharacterMovement()->bOrientRotationToMovement = !bIsAiming;

	SetStateTag(HBPlayerTags::State_Aiming, bIsAiming);

	if (IsLocallyControlled())
	{
		CameraDriver->SetAiming(bIsAiming);
	}

	AimStateChangedDelegate.Broadcast(bIsAiming);
}

void AHBPlayerCharacter::OnRep_IsSprinting()
{
	SetStateTag(HBPlayerTags::State_Sprinting, bIsSprinting);
}

// ---------- IHBAimProvider ----------

bool AHBPlayerCharacter::GetAimPoint(FVector& OutAimPoint) const
{
	return CameraDriver->TraceAimPoint(OutAimPoint);
}

bool AHBPlayerCharacter::IsMoving() const
{
	return GetVelocity().SizeSquared2D() > FMath::Square(3.0f);
}

void AHBPlayerCharacter::AddRecoil(float PitchDegrees, float YawDegrees)
{
	if (!IsLocallyControlled() || !Controller)
	{
		return;
	}

	// 입력 스케일과 무관하게 각도를 직접 더한다. 상하 한계는 PlayerCameraManager가 다음 프레임에 잘라 준다.
	FRotator ControlRotation = Controller->GetControlRotation();
	ControlRotation.Pitch += PitchDegrees;
	ControlRotation.Yaw += YawDegrees;
	Controller->SetControlRotation(ControlRotation);
}

// ---------- 상태 태그 ----------

void AHBPlayerCharacter::GetOwnedGameplayTags(FGameplayTagContainer& TagContainer) const
{
	TagContainer.AppendTags(StateTags);
}

void AHBPlayerCharacter::SetStateTag(const FGameplayTag& Tag, bool bEnabled)
{
	if (bEnabled)
	{
		StateTags.AddTag(Tag);
	}
	else
	{
		StateTags.RemoveTag(Tag);
	}
}

// ---------- 생존 상태 [Core 가정] ----------

bool AHBPlayerCharacter::IsDowned() const
{
	return PlayerMovement && PlayerMovement->IsDowned();
}

void AHBPlayerCharacter::PossessedBy(AController* NewController)
{
	Super::PossessedBy(NewController);
	BindToPlayerState();   // 서버
}

void AHBPlayerCharacter::OnRep_PlayerState()
{
	Super::OnRep_PlayerState();
	BindToPlayerState();   // 클라이언트 (다른 플레이어의 캐릭터 포함)
}

void AHBPlayerCharacter::BindToPlayerState()
{
	AHBPlayerState* HBPlayerState = GetPlayerState<AHBPlayerState>();
	if (!HBPlayerState || HBPlayerState == BoundPlayerState.Get())
	{
		return;
	}

	BoundPlayerState = HBPlayerState;
	HBPlayerState->OnLifeStateChanged.AddUniqueDynamic(this, &ThisClass::HandleLifeStateChanged);
	ApplyLifeState(HBPlayerState->GetLifeState());
}

void AHBPlayerCharacter::HandleLifeStateChanged(AHBPlayerState* ChangedPlayerState, EHBPlayerLifeState NewState)
{
	if (ChangedPlayerState == GetPlayerState())
	{
		ApplyLifeState(NewState);
	}
}

void AHBPlayerCharacter::ApplyLifeState(EHBPlayerLifeState NewState)
{
	const bool bDownedOrDead = NewState != EHBPlayerLifeState::Alive;

	if (PlayerMovement)
	{
		PlayerMovement->SetDowned(bDownedOrDead);
		if (bDownedOrDead)
		{
			PlayerMovement->SetWantsToSprint(false);
			PlayerMovement->SetWantsToAim(false);
		}
	}

	SetStateTag(HBPlayerTags::State_Downed, NewState == EHBPlayerLifeState::Downed);

	if (bDownedOrDead && IsLocallyControlled())
	{
		if (IHBWeaponHandler* Weapon = GetWeaponHandler())
		{
			Weapon->StopFire();
		}
	}

	// 3-4: Dead일 때의 캐릭터 처리(충돌, 메시, 관전 전환)는 담당이 정해진 뒤 여기에 추가한다.
}

// ---------- 무기 ----------

IHBWeaponHandler* AHBPlayerCharacter::GetWeaponHandler() const
{
	if (!CachedWeaponComponent.IsValid())
	{
		CachedWeaponComponent = FindComponentByInterface(UHBWeaponHandler::StaticClass());
	}
	return Cast<IHBWeaponHandler>(CachedWeaponComponent.Get());
}
```

### 조준 상태가 전달되는 경로

| 머신 | 경로 |
|---|---|
| 본인 클라이언트 | 입력 → `SetWantsToAim` → 이동 처리 → `SyncMovementState` → `OnRep_IsAiming` (예측) |
| 서버 | 이동 플래그 수신 → `UpdateFromCompressedFlags` → 이동 처리 → `SyncMovementState` → `bIsAiming` 변경 + `OnRep_IsAiming` |
| 다른 클라이언트 | `bIsAiming` 복제 → `OnRep_IsAiming` |

질주도 같은 경로다. Server RPC는 쓰지 않는다.

## 9. 애니메이션 인스턴스

캐릭터의 구체 클래스를 모르고도 동작하도록 `ACharacter`, `IGameplayTagAssetInterface`, `IHBWeaponHandler`만 쓴다.

### 9.1 Player/HBPlayerAnimInstance.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Animation/AnimInstance.h"
#include "HBPlayerAnimInstance.generated.h"

class ACharacter;

// System Spec 3장의 변수. 캐릭터 상태를 읽기만 하고 고치지 않는다.
UCLASS()
class BOSSRUSH_API UHBPlayerAnimInstance : public UAnimInstance
{
	GENERATED_BODY()

public:
	virtual void NativeInitializeAnimation() override;
	virtual void NativeUpdateAnimation(float DeltaSeconds) override;

protected:
	// 하체
	UPROPERTY(BlueprintReadOnly, Category = "Locomotion")
	float GroundSpeed = 0.0f;

	UPROPERTY(BlueprintReadOnly, Category = "Locomotion")
	float Direction = 0.0f;

	UPROPERTY(BlueprintReadOnly, Category = "Locomotion")
	bool bIsFalling = false;

	UPROPERTY(BlueprintReadOnly, Category = "Locomotion")
	bool bShouldMove = false;

	// 상체
	UPROPERTY(BlueprintReadOnly, Category = "Aim")
	bool bIsAiming = false;

	UPROPERTY(BlueprintReadOnly, Category = "Aim")
	float AimPitch = 0.0f;

	UPROPERTY(BlueprintReadOnly, Category = "Aim")
	float AimYaw = 0.0f;

	UPROPERTY(BlueprintReadOnly, Category = "Aim")
	bool bIsReloading = false;

	// 전신
	UPROPERTY(BlueprintReadOnly, Category = "LifeState")
	bool bIsDowned = false;

	UPROPERTY(BlueprintReadOnly, Category = "LifeState")
	bool bIsReviving = false;

private:
	UPROPERTY(Transient)
	TObjectPtr<ACharacter> OwnerCharacter;

	TWeakObjectPtr<UActorComponent> WeaponComponent;
};
```

### 9.2 Player/HBPlayerAnimInstance.cpp

```cpp
#include "Player/HBPlayerAnimInstance.h"

#include "GameFramework/Character.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "GameplayTagAssetInterface.h"
#include "Interfaces/HBWeaponHandler.h"         // 3.2
#include "Player/HBPlayerTags.h"

void UHBPlayerAnimInstance::NativeInitializeAnimation()
{
	Super::NativeInitializeAnimation();
	OwnerCharacter = Cast<ACharacter>(TryGetPawnOwner());
}

void UHBPlayerAnimInstance::NativeUpdateAnimation(float DeltaSeconds)
{
	Super::NativeUpdateAnimation(DeltaSeconds);

	if (!OwnerCharacter)
	{
		OwnerCharacter = Cast<ACharacter>(TryGetPawnOwner());
		if (!OwnerCharacter)
		{
			return;
		}
	}

	const UCharacterMovementComponent* Movement = OwnerCharacter->GetCharacterMovement();
	const FVector Velocity = OwnerCharacter->GetVelocity();
	const FRotator ActorRotation = OwnerCharacter->GetActorRotation();

	// 하체
	GroundSpeed = Velocity.Size2D();
	bIsFalling = Movement->IsFalling();
	bShouldMove = GroundSpeed > 3.0f && !Movement->GetCurrentAcceleration().IsNearlyZero();

	if (GroundSpeed > 3.0f)
	{
		// 캐릭터 기준 이동 방향 (-180 ~ 180). 정지 중에는 직전 값을 유지한다.
		const FVector LocalDirection = ActorRotation.UnrotateVector(Velocity.GetSafeNormal2D());
		Direction = FMath::RadiansToDegrees(FMath::Atan2(LocalDirection.Y, LocalDirection.X));
	}

	// 상체: 다른 플레이어의 상하 각도는 엔진이 복제하는 RemoteViewPitch에서 나온다
	const FRotator AimDelta = (OwnerCharacter->GetBaseAimRotation() - ActorRotation).GetNormalized();
	AimPitch = FMath::Clamp(AimDelta.Pitch, -90.0f, 90.0f);
	AimYaw = FMath::Clamp(AimDelta.Yaw, -90.0f, 90.0f);

	// 상태 태그를 bool로 캐시
	if (const IGameplayTagAssetInterface* TagOwner = Cast<IGameplayTagAssetInterface>(OwnerCharacter))
	{
		bIsAiming = TagOwner->HasMatchingGameplayTag(HBPlayerTags::State_Aiming);
		bIsDowned = TagOwner->HasMatchingGameplayTag(HBPlayerTags::State_Downed);
		bIsReviving = TagOwner->HasMatchingGameplayTag(HBPlayerTags::State_Reviving);
	}

	// 재장전 상태는 무기에서 읽는다
	if (!WeaponComponent.IsValid())
	{
		WeaponComponent = OwnerCharacter->FindComponentByInterface(UHBWeaponHandler::StaticClass());
	}
	const IHBWeaponHandler* Weapon = Cast<IHBWeaponHandler>(WeaponComponent.Get());
	bIsReloading = Weapon && Weapon->IsReloading();
}
```

- `Direction`은 `UKismetAnimationLibrary::CalculateDirection`을 쓰지 않고 직접 계산한다. 그 함수는 `AnimGraphRuntime` 모듈에 있는데 `Build.cs`에 없고, `Build.cs`는 Core만 고친다.
- `State.Player.Reviving` 태그는 이 코드에서 세우는 곳이 없다. 소생 진행 상태를 누가 복제하는지 정해진 뒤 3-2에서 연결한다.

## 10. 미정 항목과 코드에 남은 임시 값

### 10.1 아직 연결되지 않은 것

| 항목 | 현재 코드 | 정해지면 |
|---|---|---|
| 체력 초기화 | 주석 처리 | Core 함수 이름을 확인해 `BeginPlay`의 주석을 푼다 |
| `State.Player.Reviving` | 태그만 정의, 세우는 곳 없음 | Core가 소생 진행 상태를 복제하면 `ApplyLifeState` 옆에 추가 |
| 사망 시 캐릭터 처리 | `ApplyLifeState`에 주석만 있음 | 3-4에서 담당이 정해진 뒤 추가 |
| 상호작용 대상의 콜리전 | `ECC_Visibility` 트레이스 | 기본 `Pawn` 프로필의 캡슐은 Visibility를 무시해서 다운된 동료가 잡히지 않는다. Core와 상호작용용 채널 또는 프로필을 정한다 |
| 조준점 트레이스 채널 | `ECC_Visibility` | Core가 Weapon 채널을 등록하면 BP에서 바꾼다 |

### 10.2 코드에 남은 수치

"수치는 코드에 두지 않는다"는 규칙의 예외다.

| 값 | 위치 | 이유 |
|---|---|---|
| `InteractTraceDistance = 300` | 캐릭터 | `DA_GameRules.MaxInteractDistance`(Core)와 같은 값이다. Player가 그 에셋을 읽을 창구가 생기면 지운다 |
| `RotationRate = 540` | 캐릭터 생성자 | 데이터 명세에 없는 값. 필요하면 `UHBPlayerStatsDataAsset`에 필드 추가를 요청한다 |
| `3.0` (이동 판정 속도) | 캐릭터, AnimInstance | System Spec 3장의 `GroundSpeed > 3.0f` |

## 11. 에디터 작업

코드를 넣은 뒤 에디터에서 만드는 것이다.

| 에셋 | 작업 |
|---|---|
| `IA_Move`, `IA_Look` | Value Type을 Axis2D로 |
| `IA_Sprint`, `IA_Jump`, `IA_Aim`, `IA_Fire`, `IA_Reload`, `IA_Interact` | Value Type을 Digital (bool)로 |
| `IMC_Default` | WASD는 Swizzle·Negate 모디파이어로 2D 축에 매핑, 마우스 XY는 `IA_Look`에 매핑하고 Y에 Negate. 템플릿의 입력 에셋을 복제해 `Content/Player/Input/`으로 옮기면 빠르다 |
| `DA_Player_Default` | `UHBPlayerStatsDataAsset`로 생성. 기본값이 명세와 같다 |
| `DA_PlayerInput` | `UHBPlayerInputConfig`로 생성하고 IMC와 IA 8개를 지정 |
| `ABP_Player` | 부모 클래스를 `UHBPlayerAnimInstance`로 지정. 이벤트 그래프는 비워 둔다 |
| `BP_HBPlayerCharacter` | 부모를 `AHBPlayerCharacter`로. 메시(Z -90 근처, Yaw -90), `ABP_Player`, `PlayerStats`, `InputConfig` 지정 |
| `L_Test_Player` | World Settings의 GameMode Override에서 Default Pawn Class를 `BP_HBPlayerCharacter`로. 공용 `BP_HBGameMode`는 Core 소유라 직접 고치지 않는다 |

## 12. Core가 올라오기 전에 먼저 빌드하려면

작업 일정 4절의 대안("`ACharacter` 상속으로 먼저 만들고 나중에 부모를 바꾼다")을 쓸 때 바꿀 곳이다. 1단계(1-1 ~ 1-6) 범위는 이것만으로 빌드된다.

| 위치 | 임시 조치 |
|---|---|
| `HBPlayerCharacter.h`의 부모 | `AHBCharacterBase` → `ACharacter`, include를 `GameFramework/Character.h`로 |
| `Interfaces/HBAimProvider.h`, `HBWeaponHandler.h` | Core 승인 전에는 개인 브랜치의 `Player/`에 두고 include 경로만 바꾼다. 승인되면 `Interfaces/`로 옮긴다 |
| `BindToPlayerState`, `HandleLifeStateChanged`, `ApplyLifeState` | 함수째 `#if 0`으로 막고, `PossessedBy`·`OnRep_PlayerState`·`BeginPlay`의 호출도 막는다 |
| `Input_Interact`의 `RequestInteract` 호출 | 막아 두고 맞은 액터 이름만 로그로 찍는다 |
| `enum class EHBPlayerLifeState` 전방 선언 | 위 함수들과 함께 막는다 |

## 13. 확인 항목

빌드가 된 뒤 2인 리슨 서버 PIE(Play As Listen Server, 2명)로 확인한다.

| 단계 | 확인할 것 |
|---|---|
| 1 | 호스트와 클라이언트가 서로의 걷기·질주·점프를 끊김 없이 본다 |
| 1 | 클라이언트 화면에서 질주를 켜고 끌 때 캐릭터가 뒤로 당겨지지 않는다 (Net PktLag=100으로도 확인) |
| 1 | 카메라가 벽을 뚫지 않는다 |
| 2 | 조준하면 카메라가 당겨지고 이동 속도가 270으로 줄어든다 |
| 2 | 조준 중 캐릭터가 카메라 방향을 보고, 상대 화면에서도 같은 방향을 본다 |
| 2 | 상대 화면에서 조준 자세와 상하 조준 각도가 보인다 |
| 2 | 조준한 채 질주 키를 눌러도 질주하지 않는다 |
| 3 | 다운되면 조준·질주·사격·점프가 막히고 속도가 120이 된다 |
| 3 | 소생되면 입력이 돌아온다 |

## 14. 설계 문서와 달라진 점

코드를 쓰면서 `Player_클래스_구성_설계.md`에서 바꾼 것이다. 설계 문서도 같이 고쳤다.

| 항목 | 이전 | 변경 | 이유 |
|---|---|---|---|
| 사격·재장전 입력 전달 | 캐릭터가 델리게이트를 방송하고 Combat이 바인딩 | `IHBWeaponHandler` 인터페이스를 Player가 호출 | 캐릭터의 델리게이트에 바인딩하려면 Combat이 `Player/` 헤더를 include해야 해서 작업 규칙에 어긋난다 |
| 재장전 상태 조회 | 창구 미정 | `IHBWeaponHandler::IsReloading()` | 위 인터페이스에 합쳤다 |
| 질주 조건 | 전방 입력이 있을 때 | 이동 입력이 있을 때 | 평상시에는 캐릭터가 이동 방향으로 돌아서 "전방"을 따질 수 없다 |
| 상태 태그 등록 | Core에 ini 등록 요청 | 네이티브 태그로 코드에서 등록 | 설정 파일을 고치지 않아도 된다 |
| Core 요청 | 인터페이스 1개 | 인터페이스 2개와 `AHBCharacterBase`의 `FObjectInitializer` 생성자 | 생성자가 없으면 이동 컴포넌트를 교체할 수 없다 |
