# 엔진 함수의 예외 처리를 확인하는 방법

작성일: 2026-12-09 (수) · 담당: Part 2 Player · 관련 문서: `Player_1주차_코드.md` 5.2

`Input_Move`는 `Controller`를 null 검사하지만 `Input_Look`은 하지 않는다. 이 차이는 부르는 엔진 함수가 안에서 검사를 하느냐에 달려 있다. 어떤 함수가 안에서 null 검사를 하는지는 문서에 정리되어 있지 않아서 엔진 소스를 열어 봐야 정확히 알 수 있다.

공부할 것은 세 가지다.

1. 엔진 소스 읽기
2. 게임플레이 프레임워크: 빙의와 생명주기
3. 네트워크 역할

## 1. 엔진 소스 읽기

런처로 설치한 엔진에도 `.cpp` 소스가 들어 있다 (보통 `UE_5.5/Engine/Source/Runtime/Engine/`). 이 프로젝트는 UE 5.5를 쓴다.

엔진 함수를 부를 때 F12(정의로 이동)로 들어가서 함수 첫 몇 줄을 본다. 확인할 것은 다음과 같다.

| 함수 안에 있는 것 | 뜻 | 부르는 쪽에서 할 일 |
|---|---|---|
| `if (Controller && ...)` 같은 조기 반환 | 안전하게 무시한다 | 체크하지 않아도 된다 |
| `check(...)`, `CastChecked<>` | 조건이 틀리면 의도적으로 크래시를 낸다 | 부르기 전에 반드시 보장해야 한다 |
| `ensure(...)` | 로그와 콜스택을 남기고 계속 진행한다 | 버그로 보고 고쳐야 한다 |
| 검사 없이 바로 역참조 | null이면 크래시가 난다 | 부르는 쪽에서 체크해야 한다 |

### 예: Input_Look에 체크가 필요 없는 이유

```cpp
// APawn::AddControllerYawInput (엔진 코드)
if (Val != 0.f && Controller && Controller->IsLocalPlayerController())
{
	APlayerController* const PC = CastChecked<APlayerController>(Controller);
	PC->AddYawInput(Val);
}
```

| 함수 | Controller를 직접 쓰나 | 체크 필요 |
|---|---|---|
| `Input_Move` | `Controller->GetControlRotation()`을 직접 부른다 | 필요 |
| `Input_Look` | `AddControllerYawInput`/`PitchInput`이 안에서 검사한다 | 불필요 |
| `Input_JumpStarted` | `Jump()`는 Controller를 쓰지 않는다 | 불필요 |

`APawn::GetControlRotation()`은 Controller가 없으면 `FRotator::ZeroRotator`를 돌려준다. 그래서 `Input_Move`에서 이 함수를 써도 크래시는 나지 않지만, 대신 월드 X축 방향으로 움직이는 엉뚱한 동작이 된다. 아예 이동하지 않고 돌아가는 지금 방식이 더 명확하다.

### 먼저 읽을 파일

Player 파트에서 자주 부르는 것 위주다.

| 파일 | 볼 함수 |
|---|---|
| `Pawn.cpp` | `AddMovementInput`, `AddControllerYaw/PitchInput`, `GetControlRotation`, `IsLocallyControlled`, `PawnClientRestart` |
| `Character.cpp` | `Jump`, `StopJumping`, `CheckJumpInput`, `ResetJumpState` |
| `CharacterMovementComponent.cpp` | `ControlledCharacterMove`, `ReplicateMoveToServer` (2·4주차에 중요) |
| `PlayerController.cpp` | `Possess`/`OnPossess`/`OnUnPossess`, `ProcessPlayerInput` |
| `EnhancedPlayerInput.cpp` (플러그인) | 트리거·이벤트 처리 |

### 도구

- 런처 → 엔진 옵션에서 "Editor symbols for debugging"을 설치하면 디버거로 엔진 코드 안까지 단계별로 들어갈 수 있다.
- Rider를 쓰면 엔진 소스 탐색과 "Find Usages"가 VS보다 빠르다.

## 2. 게임플레이 프레임워크: 빙의와 생명주기

`Controller`가 언제 생기고 언제 사라지는지 알아야 "여기서 null일 수 있나"를 판단할 수 있다.

- `Possess` → `OnPossess` → `PossessedBy`(서버) / `OnRep_Controller`(클라이언트) → `PawnClientRestart` → `SetupPlayerInputComponent` 순서
- `UnPossess`, 폰 파괴, 리스폰 시 무엇이 어떤 순서로 정리되는지
- `BeginPlay`가 빙의보다 먼저 불릴 수 있다는 점 (`BeginPlay`에서 `Controller`를 믿으면 안 되는 이유)

입력은 틱 안에서 몰아서 처리된다. 같은 프레임에서 앞서 처리된 입력이나 이벤트 때문에 `UnPossess`가 되면(사망, 관전 전환, 리스폰 등), 그 프레임에 남은 바인딩이 `Controller`가 비어 있는 상태로 불릴 수 있다. 4주차 이후 다운·사망·부활과 관전 카메라가 들어오면 이런 순간이 늘어난다.

공식 문서 "Gameplay Framework"와 "Actor Lifecycle"을 읽고, 위 함수에 중단점을 걸고 PIE를 돌려 실제 호출 순서를 확인한다.

## 3. 네트워크 역할

머신마다 `Controller`가 있는지가 다르다.

| 머신 | 내 캐릭터 | 다른 플레이어 캐릭터 |
|---|---|---|
| 서버 (호스트) | Controller 있음 | Controller 있음 (서버는 모든 PlayerController를 가짐) |
| 클라이언트 | Controller 있음 (Autonomous Proxy) | Controller 없음 (Simulated Proxy) |

`PlayerController`는 소유한 클라이언트에만 복제된다. 그래서 다른 클라이언트에 보이는 캐릭터 사본에서는 `Controller`가 항상 null이다.

입력 함수는 로컬 캐릭터에서만 불리므로 문제가 없다. 하지만 `Tick`, 애니메이션(`UHBPlayerAnimInstance`, 3주차), 조준 각도 계산에서 `Controller`를 쓰면 다른 플레이어 캐릭터에서 바로 문제가 된다. 그런 곳에서는 `GetBaseAimRotation()`처럼 복제된 값을 쓰는 함수를 쓴다.

공부할 키워드: `ENetRole`(Authority / AutonomousProxy / SimulatedProxy), `HasAuthority`, `IsLocallyControlled`, `GetBaseAimRotation`, `RemoteViewPitch`, 공식 문서 "Networking Overview"와 "Actor Role and RemoteRole".

## 4. 추천 순서

| 시기 | 할 것 |
|---|---|
| 1주차 | `Pawn.cpp`의 `AddMovementInput`, `AddControllerYawInput`, `GetControlRotation`을 직접 열어 본다 |
| 1주차 E단계 (2인 PIE) | `PossessedBy`, `PawnClientRestart`, `SetupPlayerInputComponent`, `BeginPlay`에 로그를 넣고 호스트와 클라이언트에서 호출 순서, `Controller` 유무, `GetLocalRole()`을 찍어 본다 |
| 3주차 전 | 네트워크 역할과 `GetBaseAimRotation`. 애니메이션에서 다른 플레이어의 조준 각도를 보여 줄 때 바로 필요하다 |
