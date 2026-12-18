# 이동 예측(Saved Move) 공부 정리

작성일: 2026-12-18 (금) · 담당: Part 2 Player · 관련 문서: `Player_2주차_코드.md` 4장 (E. 조준 이동 속도)

`Player_2주차_코드.md` 4.5 "동작 설명"의 큰 흐름은 이해했는데, 세부 코드가 왜 그렇게 생겼는지 이해하려면 무엇을 알아야 하는지 정리했다. 엔진 줄 번호는 이 프로젝트가 쓰는 **UE 5.5** 소스 기준이다 (`E:\Epic Games\UE_5.5\Engine\Source\Runtime\Engine\`).

## 목차

1. [필요한 지식](#1-필요한-지식)
2. [네트워크 역할 다시 보기](#2-네트워크-역할-다시-보기)
3. [클라이언트 예측과 서버 보정](#3-클라이언트-예측과-서버-보정)
4. [CMC가 예측과 보정을 구현한 방식](#4-cmc가-예측과-보정을-구현한-방식)
5. [압축 플래그 `CompressedFlags`](#5-압축-플래그-compressedflags)
6. [조준 코드와 개념 연결](#6-조준-코드와-개념-연결)
7. [헷갈리는 변수 정리](#7-헷갈리는-변수-정리)
8. [눈으로 확인하기](#8-눈으로-확인하기)
9. [공부 순서와 참고 자료](#9-공부-순서와-참고-자료)

---

## 1. 필요한 지식

4.5가 갑자기 어려운 이유는 C++ 문법이 아니라, 그 밑에 깔린 **"클라이언트 예측과 서버 보정"** 이라는 네트워크 개념 때문이다. 이걸 모르면 "왜 기록을 남기지?", "왜 재생하지?", "왜 되돌리지?"가 전부 이유 없는 코드로 보인다.

| 단계 | 지식 | 4장에서 해결되는 부분 | 지금 수준 |
|---|---|---|---|
| 1 | 네트워크 역할 (Authority, AutonomousProxy, SimulatedProxy, 리슨 서버 호스트) | "서버에서만 `SetAiming`", "본인 클라이언트에만 이동 기록이 있다" | 1주차에 일부 봄 |
| 2 | 복제와 RPC | "`bIsAiming`이 다른 클라이언트에 복제된다" | D-3에서 해봄 |
| 3 | **클라이언트 예측과 서버 보정** (엔진과 무관한 게임 네트워크 이론) | 4.5의 1·2번 전체, "보정", "재생"이라는 말 자체 | **빠져 있다** |
| 4 | CMC(Character Movement Component)가 3을 구현한 방식 | `ClientUpdatePositionAfterServerUpdate`를 덮어쓴 이유 | 3을 알면 금방 읽힌다 |
| 5 | C++ 보조 지식: 비트 연산(`&`, `|`), UObject가 아닌 일반 클래스 상속, `TSharedPtr` | `GetCompressedFlags`, `AllocateNewMove` | 필요할 때 찾아본다 |

3을 먼저 이해하고, 4는 엔진 소스를 따라가며 확인한다.

## 2. 네트워크 역할 다시 보기

같은 캐릭터라도 머신마다 역할이 다르다. 클라이언트 A가 조종하는 캐릭터를 기준으로 본다.

| 머신 | 그 캐릭터의 역할 | 이동을 어떻게 하나 |
|---|---|---|
| 서버 (리슨 서버 호스트) | `ROLE_Authority` | 클라이언트 A가 보낸 이동을 받아 **진짜 결과**를 계산한다 |
| 클라이언트 A | `ROLE_AutonomousProxy` (본인 캐릭터) | 입력대로 **바로** 움직이고, 기록해서 서버로 보낸다 |
| 클라이언트 B | `ROLE_SimulatedProxy` (남의 캐릭터) | 서버가 복제해 준 위치를 따라간다. 입력도 기록도 없다 |

호스트 본인의 캐릭터는 서버가 직접 조종하므로 보낼 곳도 보정받을 일도 없다. `ControlledCharacterMove`(cpp:6226)를 보면 갈림길이 그대로 있다.

```cpp
if (CharacterOwner->GetLocalRole() == ROLE_Authority)
{
	PerformMovement(DeltaSeconds);                     // 호스트 본인: 바로 계산하고 끝
}
else if (CharacterOwner->GetLocalRole() == ROLE_AutonomousProxy && IsNetMode(NM_Client))
{
	ReplicateMoveToServer(DeltaSeconds, Acceleration); // 클라이언트 본인: 예측 + 기록 + 전송
}
```

그래서 이 문서의 "기록", "보정", "재생"은 전부 **클라이언트 본인 캐릭터** 이야기다.

## 3. 클라이언트 예측과 서버 보정

### 3.1 예측이 없으면

서버가 위치의 주인이다. 클라이언트가 입력을 보내고 서버의 답을 받은 뒤에야 움직이면, 지연이 100ms일 때 키를 누르고 0.1초 뒤에야 캐릭터가 움직인다. 조작감이 나빠서 쓸 수 없다.

### 3.2 예측 (Client-side Prediction)

클라이언트는 서버의 답을 기다리지 않고 **자기 입력으로 바로 움직인다**. 서버도 같은 입력으로 같은 계산을 하므로, 계산 방법만 같으면 결과도 같을 것이라고 기대하는 것이다.

### 3.3 보정과 재생 (Server Reconciliation)

결과가 다를 수 있다 (서버에서만 맞은 넉백, 부동소수점 차이, 조건 차이 등). 그래서 클라이언트는 이동마다 기록을 남기고, 서버가 "다르다"고 하면 고친다.

```
시간 →
클라이언트: [이동1][이동2][이동3][이동4][이동5] ...  ← 서버 답을 기다리지 않고 바로 움직임 (예측)
            기록1  기록2  기록3  기록4  기록5         ← 각 이동을 기록해 둠 (FSavedMove)
               └─── 서버로 전송 (ServerMove) ───┐
서버:                              [이동1 계산] → "이동1 결과 위치가 달라!" (보정, ClientAdjustPosition)
                                                    │
클라이언트:  ←──────────────────────────────────────┘
            위치를 서버 값으로 되돌림 → 아직 확인받지 않은 기록2~5를 다시 실행 (재생)
```

- **기록을 남기는 이유**: 보정을 받으면 그 뒤의 이동을 다시 실행해야 한다.
- **재생하는 이유**: 서버 답은 과거(이동1) 기준이다. 서버 위치로 되돌린 뒤 그 뒤의 입력을 다시 적용해야 "지금" 위치가 된다.
- **확인받은 기록은 지운다**: 서버가 "이동1 맞음"이라고 하면 기록1은 필요 없다 (`ClientAckGoodMove`).

### 3.4 조준이 왜 여기에 들어가야 하나

조준하면 속도가 450에서 270으로 바뀐다. 서버와 재생 중인 클라이언트가 **"그 이동 순간에 조준 중이었는지"** 를 모르면 같은 입력으로 다른 거리를 계산하고, 그 차이만큼 보정이 계속 일어나 화면이 튄다.

`Server_SetAiming` RPC로 따로 알리면 안 되는 이유도 이것이다. RPC는 이동 패킷과 따로 도착해서 서버가 몇 프레임 동안 다른 속도로 계산할 수 있다. 조준 상태를 **이동 기록 안에** 넣으면 항상 그 이동과 함께 도착한다.

## 4. CMC가 예측과 보정을 구현한 방식

### 4.1 등장하는 것들

| 이름 | 종류 | 하는 일 | 위치 |
|---|---|---|---|
| `FSavedMove_Character` | 일반 C++ 클래스 | 이동 한 프레임의 기록 (시간, 가속도, 결과 위치, 플래그 …) | h:2895 |
| `FSavedMovePtr` | `TSharedPtr<FSavedMove_Character>` | 기록을 가리키는 포인터 | h:117 |
| `FNetworkPredictionData_Client_Character` | 일반 C++ 클래스 | 클라이언트 쪽 예측 데이터. 기록 목록(`SavedMoves`)을 가진다 | h:3080 |

`FSavedMove`는 UObject가 아니다. `UCLASS`, `GENERATED_BODY`가 없고, 언리얼 GC가 아니라 `TSharedPtr`가 수명을 관리한다. 그래서 `new`로 만들어 `FSavedMovePtr`에 넘긴다 (`AllocateNewMove`).

### 4.2 함수 흐름

h는 `Classes/GameFramework/CharacterMovementComponent.h`, cpp는 `Private/Components/CharacterMovementComponent.cpp`다.

**① 클라이언트: 예측하고 기록하고 보낸다**

| 순서 | 함수 | cpp 줄 | 하는 일 |
|---|---|---|---|
| 1 | `ControlledCharacterMove` | 6226 | 역할을 보고 `ReplicateMoveToServer`로 간다 |
| 2 | `ReplicateMoveToServer` | 8666 | 아래 3 ~ 6을 한다 |
| 3 | ㄴ `CreateSavedMove` → `AllocateNewMove` | 12126 | 새 기록을 만든다. **여기서 우리 클래스(`FHBSavedMove_Player`)가 만들어진다** |
| 4 | ㄴ `FSavedMove_Character::SetMoveFor` | 12355 | 지금 상태를 기록에 복사한다. **조준 여부도 여기서 복사** |
| 5 | ㄴ `CanCombineWith` | 12676 | 직전 기록과 합칠 수 있으면 합친다 (보낼 양을 줄이려고) |
| 6 | ㄴ `PerformMovement` | 2640 | 실제로 움직인다 (**예측**). 그 뒤 `SavedMoves.Push`로 기록을 쌓는다 |
| 7 | ㄴ `CallServerMovePacked` | 8897 | 서버로 보낸다. 플래그는 `GetCompressedFlags`(12959)로 만든다 |

**② 서버: 같은 이동을 계산하고 비교한다**

| 순서 | 함수 | cpp 줄 | 하는 일 |
|---|---|---|---|
| 1 | `ServerMovePacked_ServerReceive` | 9637 | 패킷을 받는다 |
| 2 | `ServerMove_PerformMovement` | 9723 | 받은 이동 하나를 처리한다 |
| 3 | ㄴ `MoveAutonomous` | 10379 | **맨 처음에 `UpdateFromCompressedFlags`** 를 부르고, 그다음 이동을 계산한다 |
| 4 | ㄴ `UpdateFromCompressedFlags` | 12984 | 플래그 1바이트를 상태 변수로 되돌린다 |
| 5 | ㄴ `ServerMoveHandleClientError` | 9934 | 클라이언트가 보낸 결과 위치와 서버 결과를 비교한다 (`ServerCheckClientError`, 10250) |
| 6 | `SendClientAdjustment` | 10773 | 다르면 보정을, 같으면 "맞음"을 보낸다 |

**③ 클라이언트: 답을 받아 고친다**

| 순서 | 함수 | cpp 줄 | 하는 일 |
|---|---|---|---|
| 1a | `ClientAckGoodMove_Implementation` | 11302 | "맞음": 그 기록까지 지운다 (`AckMove`) |
| 1b | `ClientAdjustPosition_Implementation` | 10928 | "다름": 그 기록까지 지우고, 위치를 서버 값으로 바꾸고, `bUpdatePosition = true` |
| 2 | `TickComponent` | 1576 (1668에서 호출) | `bUpdatePosition`이면 재생을 시작한다 |
| 3 | `ClientUpdatePositionAfterServerUpdate` | 8365 | 남은 기록을 하나씩 **재생**한다 |

### 4.3 재생 코드 자세히 (cpp:8365)

```cpp
// 재생 전에 "지금 진짜 값"을 저장해 둔다
const bool bRealPressedJump = CharacterOwner->bPressedJump;
const bool bRealCrouch = bWantsToCrouch;
...
for (int32 i = 0; i < ClientData->SavedMoves.Num(); i++)
{
	FSavedMove_Character* const CurrentMove = ClientData->SavedMoves[i].Get();
	CurrentMove->PrepMoveFor(CharacterOwner);
	MoveAutonomous(CurrentMove->TimeStamp, CurrentMove->DeltaTime,
	               CurrentMove->GetCompressedFlags(), CurrentMove->Acceleration);
	...
}
...
// 재생이 끝나면 저장해 둔 진짜 값으로 되돌린다
```

여기서 두 가지를 알 수 있다.

1. **재생도 `MoveAutonomous`를 부른다.** 그래서 `UpdateFromCompressedFlags`는 서버뿐 아니라 **클라이언트에서 재생할 때도 불린다**. 기록마다 그 시점의 플래그로 `bWantsToAim`이 바뀌므로, 재생은 과거 조준 상태로 정확히 다시 계산된다.
2. **엔진은 자기가 아는 값(점프, 웅크리기)만 저장했다가 되돌린다.** 우리가 추가한 `bWantsToAim`은 모르므로, 그대로 두면 재생이 끝난 뒤 **마지막 기록의 값**으로 남는다. 보정이 일어난 바로 그 프레임에 우클릭을 눌렀다면 그 입력이 사라질 수 있다.

## 5. 압축 플래그 `CompressedFlags`

기록의 bool 값들을 비트로 모아 **이동 패킷마다 1바이트**로 보낸다 (h:3042 ~ 3050).

| 비트 | 이름 | 용도 |
|---|---|---|
| 0x01 | `FLAG_JumpPressed` | 엔진: 점프 |
| 0x02 | `FLAG_WantsToCrouch` | 엔진: 웅크리기 |
| 0x04, 0x08 | `FLAG_Reserved_1/2` | 엔진 예약. 쓰지 않는다 |
| 0x10 | `FLAG_Custom_0` | **조준 (2주차 E)** |
| 0x20 | `FLAG_Custom_1` | 질주 (4주차) |
| 0x40, 0x80 | `FLAG_Custom_2/3` | 여유 |

```cpp
Flags |= FLAG_Custom_0;                        // 넣기: 0x10 비트를 켠다
(Flags & FLAG_Custom_0) != 0                   // 읽기: 0x10 비트가 켜져 있나
```

### 비트 필드와의 차이

`uint8 bIsAiming : 1;` 같은 비트 필드는 **메모리** 이야기다. CPU는 바이트 단위로만 읽고 쓰므로 bool 하나를 1비트로 만들어도 이득이 거의 없고, 여러 개를 한 바이트에 모을 때 공간이 준다.

**네트워크**는 다르다. 언리얼 네트워크 스트림(`FBitWriter`)은 비트 단위라서, 복제되는 bool은 선언 방식과 상관없이 패킷에서 1비트다. `CompressedFlags`는 bool 여러 개를 직접 한 바이트에 모아 이동과 **같은 패킷에** 싣는 장치다.

## 6. 조준 코드와 개념 연결

`Player_2주차_코드.md` 4.2, 4.3의 각 부분이 3 ~ 5절의 어디에 해당하는지 정리했다.

| 코드 | 덮어쓰는 엔진 함수 | 3 ~ 5절의 어디 | 왜 필요한가 |
|---|---|---|---|
| `FHBNetworkPredictionData_Client_Player::AllocateNewMove` | ①-3 | 기록 만들기 | 엔진 기본 기록에는 조준 칸이 없다. 우리 기록 클래스를 쓰게 한다 |
| `UHBPlayerMovementComponent::GetPredictionData_Client` | — | 기록 만들기 | 위 예측 데이터 클래스를 쓰게 한다 |
| `FHBSavedMove_Player::Clear` | — | 기록 재사용 | 기록 객체는 재사용된다. 이전 값이 남지 않게 지운다 |
| `FHBSavedMove_Player::SetMoveFor` | ①-4 | 기록하기 | 그 순간의 `bWantsToAim`을 `bSavedWantsToAim`에 복사한다 |
| `FHBSavedMove_Player::CanCombineWith` | ①-5 | 기록 합치기 | 조준 여부가 다른 이동을 합치면 전환 순간이 사라진다 |
| `FHBSavedMove_Player::GetCompressedFlags` | ①-7 | 보내기 | `bSavedWantsToAim`을 `FLAG_Custom_0`으로 바꾼다 |
| `UHBPlayerMovementComponent::UpdateFromCompressedFlags` | ②-4, ③-3 | 받기, 재생 | 플래그를 `bWantsToAim`으로 되돌린다. 서버일 때만 `SetAiming`으로 `bIsAiming`을 바꾼다 (재생 중인 클라이언트에서는 바꾸지 않는다) |
| `UHBPlayerMovementComponent::GetMaxSpeed` | ①-6, ②-3, ③-3 | 계산 | 세 곳 모두 같은 `bWantsToAim`으로 같은 속도를 낸다 |
| `UHBPlayerMovementComponent::ClientUpdatePositionAfterServerUpdate` | ③-3 | 재생 | 재생 전 값을 저장했다가 되돌린다 (4.3의 2번) |

`PrepMoveFor`는 덮어쓰지 않는다. 재생할 때 `MoveAutonomous` → `UpdateFromCompressedFlags`가 기록의 플래그로 `bWantsToAim`을 이미 맞춰 주기 때문이다.

## 7. 헷갈리는 변수 정리

| 변수 | 위치 | 존재하는 곳 | 뜻 | 쓰는 곳 |
|---|---|---|---|---|
| `AimSpeedMultiplier` | 이동 컴포넌트 | 모든 머신 | 조준 중 속도 **배율** 0.6 (DA의 `ADSSpeedMultiplier`를 복사) | `GetMaxSpeed()` |
| `bWantsToAim` | 이동 컴포넌트 | 본인 클라이언트, 서버 | **지금** 이동 계산에 쓸 조준 상태 | `GetMaxSpeed()` |
| `bSavedWantsToAim` | `FHBSavedMove_Player` | 본인 클라이언트만 | **그 이동 기록 시점의** 조준 상태 (기록마다 따로) | 플래그 만들기, 합치기 판단 |
| `bIsAiming` | 캐릭터 | 모든 머신 (복제) | 게임 전체가 보는 조준 상태 | 카메라, 몸 방향, 애니메이션, UI |

`bWantsToAim`을 정하는 쪽:

- **본인 클라이언트**: 우클릭 입력으로 바로 바꾼다 (예측). 재생 중에는 잠깐 과거 값이 됐다가 재생이 끝나면 원래 값으로 돌아온다.
- **서버**: `UpdateFromCompressedFlags()`가 받은 플래그로 바꾼다.
- **호스트 본인 캐릭터**: 기록을 거치지 않으므로 입력에서 직접 바꾼다.

```
[본인 클라이언트]  입력 → bWantsToAim → (이동마다) bSavedWantsToAim → FLAG_Custom_0
                                                                    │  ServerMove
[서버]             FLAG_Custom_0 → bWantsToAim → bIsAiming ─────────┘
                                                    │  복제 (COND_SkipOwner)
[다른 클라이언트]                               bIsAiming → 몸 방향·애니메이션
```

`AimSpeedMultiplier`를 DA에서 직접 읽지 않고 복사해 두는 이유:

1. `GetMaxSpeed()`는 자주 불린다 (매 프레임, 재생 중에는 기록마다). 매번 캐릭터로 캐스트하고 DA를 찾지 않는다. 이동 컴포넌트가 캐릭터와 DA를 몰라도 된다. `WalkSpeed`를 `MaxWalkSpeed`에 복사하는 것과 같은 방식이다.
2. DA는 모든 플레이어가 공유하는 에셋이라 게임 중에 고치면 안 된다. 나중에 능력치 효과(안건 5)로 플레이어마다 배율이 달라지면 복사본만 바꾼다.

서버와 본인 클라이언트 **양쪽에서** 복사해야 한다. 기본값이 1.0이라 빼먹으면 오류 없이 "조준해도 안 느려짐"으로만 보인다.

## 8. 눈으로 확인하기

PIE (Listen Server, 2명)에서 **클라이언트 창**의 콘솔에 넣는다.

| 명령 | 효과 |
|---|---|
| `NetEmulation.PktLag 200` | 지연 200ms를 넣는다 |
| `p.NetShowCorrections 1` | 보정이 일어날 때 서버 위치와 클라이언트 위치를 캡슐로 그린다 (cpp:394) |
| `stat net` | 네트워크 통계 |

실험:

1. **E 구현 전**: 조준 속도를 `MaxWalkSpeed`만 바꾸는 식으로 잠깐 만들어 조준하며 걸으면, 조준을 켜고 끌 때마다 보정 캡슐이 그려진다. (확인만 하고 커밋하지 않는다)
2. **E 구현 후**: 같은 동작에서 보정 캡슐이 거의 보이지 않아야 한다. 이것이 H-6이다.

## 9. 공부 순서와 참고 자료

1. **개념 (3절)**: Gabriel Gambetta, "Fast-Paced Multiplayer" 시리즈의 *Client-Side Prediction and Server Reconciliation* 편. 그림 위주라 빠르다. 엔진과 무관한 이론이다.
2. **언리얼 공식 문서**: "Understanding Networked Movement in the Character Movement Component". 3절의 개념이 CMC의 어떤 함수에 대응하는지 본다.
3. **엔진 소스 (4절)**: 1주차 `Player_엔진_소스_공부_방법.md`처럼 F12로 들어가 4.2의 표 순서대로 따라간다. 다 읽지 말고 흐름만 본다.
   `ReplicateMoveToServer` → `ServerMove_PerformMovement` → `MoveAutonomous` → `UpdateFromCompressedFlags` → `ClientAdjustPosition_Implementation` → `ClientUpdatePositionAfterServerUpdate`
4. **직접 보기 (8절)**: 지연을 넣고 보정 캡슐을 본다.
5. **C++ 보조 (5절)**: 비트 연산과 `TSharedPtr`는 막힐 때 찾아본다.
