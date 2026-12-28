# Player 파트(Part 2) 3주차 디스코드 요청·질문

작성일: 2026-12-22 (화) · 담당: Part 2 Player · 받는 사람: Part 1 Core, Part 3 Combat

디스코드 메시지는 2000자 제한이 있어 Core 1개, Combat 2개로 나눴다. 각 블록 안의 내용을 그대로 복사해 보낸다.

보낸 날: Combat 1 ~ 3 (메시지 1)은 12/22에 보냈다. Combat 4 ~ 6 (메시지 2)은 12/23에 보내기로 했으나, 12/25에 5번만 따로 보냈다. 4번은 아직 보내지 않았다 (PR #13에서도 카메라 트레이스 시작점은 그대로다).

Core 메시지는 보내지 않는다 (12/22 결정). Core 파일은 Player가 직접 고쳐 PR을 올리고 Core 리뷰를 받으면 된다. Core 1 ~ 3은 해당 작업의 PR 설명에 적는다 (다운 동작: 4주차, 소켓: G-2, `Types/` 상수: Combat 3번 답이 온 뒤).

| 받는 사람 | # | 내용 | 관련 작업 |
|---|---|---|---|
| Core | 1 | 다운·소생 중 캐릭터 동작 역할 나누기 (2주차 Core 요청 4번의 남은 부분) | 4주차 |
| Core | 2 | 무기 소켓을 스켈레톤과 메시 중 어디에 달지 | G-2 |
| Core | 3 | `Types/HBCombatTypes.h`에 상수 추가 허락 (2주차 Core 요청 3번 대체) | 조준점 코드 정리 |
| Combat | 1 | 반동 단위와 계산 주체 (안건 6) | H-1 |
| Combat | 2 | 소켓 이름 `WeaponSocket_R` | G-1, G-4 |
| Combat | 3 | WeaponTrace 공용 상수 | 조준점 코드 정리 |
| Combat | 4 | `HBWeaponComponent.cpp:233` 카메라 트레이스 시작점 | 사격 판정 |
| Combat | 5 | 사격 동작: 발사 이벤트와 `FireMontage` | F-2 |
| Combat | 6 | 재장전 시 조준 해제와 `IHBWeaponHandler` 일정 | A-5, F-3 |

## Core 메시지

````
[Player → Core] 3주차 질문 드립니다

**1. 다운·소생 중 캐릭터 동작 (지난 #4의 남은 부분)**
PR #7로 체력 0 → GameMode 다운 처리 연결은 해결됐습니다. 감사합니다!
남은 건 다운·소생 중 캐릭터 동작인데, 지금 이걸 하는 코드가 없습니다.
- 다운 (State_Player_Downed): 기어가기 속도(DownedCrawlSpeed 120) 적용, 사격·조준·점프 입력 차단, 다운 자세
- 소생하는 사람 (State_Player_Reviving): 이동·사격 차단
→ Player가 OnStateTagChanged에서 이 태그를 보고 처리해도 될까요? 4주차 작업이라 그 전까지만 답 주시면 됩니다.

**2. 무기 소켓 위치**
무기를 손에 붙일 소켓(WeaponSocket_R, hand_r에 붙임)을 추가하려고 합니다. 스켈레톤 SK_Mannequin이 공용 폴더(Characters/Mannequins/)에 있어서 여쭤봅니다.
- A) 스켈레톤 SK_Mannequin에 추가 (이 스켈레톤을 쓰는 모든 메시에 적용)
- B) SKM_Manny 메시에만 추가
→ 어느 쪽이 좋을까요? 공용 폴더 에셋이라 수정 허락도 부탁드립니다.

**3. WeaponTrace 이름 (지난 #3) — 요청 바꿉니다**
#define ECC_WeaponTrace 요청은 취소합니다. 대신 Combat과 상의해서 Types/HBCombatTypes.h에 상수 하나를 두려고 합니다.
```cpp
namespace HBCollision
{
	inline constexpr ECollisionChannel WeaponTrace = ECC_GameTraceChannel2;
}
```
→ Types/ 폴더 파일이라 추가해도 괜찮은지 확인 부탁드립니다.
````

## Combat 메시지 1

````
[Player → Combat] 3주차 질문·제안 드립니다 (1/2)

**1. 반동 단위와 계산 주체 (안건 6)**
VerticalRecoil 1.2 / HorizontalRecoilRange 0.6 / RecoilRecoverySpeed 8의 단위가 코드 주석과 Notion 명세 어디에도 없습니다.
- VerticalRecoil: 한 발당 시점이 위로 올라가는 각도(도)인가요?
- HorizontalRecoilRange: 한 발마다 ±0.6도 안에서 랜덤인가요?
- RecoilRecoverySpeed: 초당 회복 각도(도/초)인가요, 보간 속도(FInterpTo의 InterpSpeed)인가요?
- 계산 주체: Combat이 한 발마다 (Pitch, Yaw)를 계산해 넘기고, Player가 카메라에 더하고 회복시키는 방식으로 할까요? 그러면 IHBAimProvider에 AddRecoil(Pitch, Yaw, RecoverySpeed)를 추가하겠습니다.

**2. 무기 소켓 이름**
캐릭터 오른손(hand_r)에 WeaponSocket_R 소켓을 추가하려고 합니다. 무기를 붙일 때(AttachToComponent) 이 이름을 쓰시면 될까요?
이름을 Combat 코드에 하드코딩하기 싫으면, 캐릭터가 GetWeaponAttachSocketName()으로 알려 주는 방식도 됩니다.

**3. WeaponTrace 채널 공용 상수**
지금 HBWeaponComponent.cpp:28과 HBPlayerCharacter.cpp:28에서 ECC_GameTraceChannel2를 각자 정의하고 있습니다. Types/HBCombatTypes.h에 하나로 두면 어떨까요?
```cpp
#include "Engine/EngineTypes.h"   // ECollisionChannel

namespace HBCollision
{
	inline constexpr ECollisionChannel WeaponTrace = ECC_GameTraceChannel2;
}
```
HBWeaponComponent.cpp는 28줄을 지우고, 233·285·308·411줄의 WeaponTraceChannel을 HBCollision::WeaponTrace로 바꾸면 됩니다.
→ 직접 넣으실지, 제가 PR을 올리고 리뷰해 주실지 정해 주세요.
````

## Combat 메시지 2

````
[Player → Combat] (2/2)

**4. HBWeaponComponent.cpp:233 카메라 트레이스 시작점**
233줄은 카메라 위치(ViewLocation)부터 조준점 트레이스를 합니다. 그런데 숄더뷰라 카메라가 캐릭터 뒤에 있어서, 캐릭터 바로 뒤의 낮은 엄폐물이나 뒤에 선 팀원을 먼저 맞힐 수 있습니다.
그러면 조준점이 캐릭터 뒤쪽에 잡히고, 293줄 "조준점이 총구 뒤" 검사에 걸려 발사가 막힙니다.
Player GetAimPoint()는 이걸 피하려고 시작점을 캐릭터 위치까지 앞으로 당깁니다 (HBPlayerCharacter.cpp:266-267). 233줄도 같은 방식이면 어떨까요?
```cpp
const double DistanceToOwner = FMath::Max(0.0, FVector::DotProduct(Owner->GetActorLocation() - ViewLocation, ViewDirection));
const FVector AimTraceStart = ViewLocation + ViewDirection * DistanceToOwner;
const bool bAimHit = World->LineTraceSingleByChannel(AimHit, AimTraceStart, AimTraceEnd, WeaponTraceChannel, TraceParams);
```

**5. 사격 동작 (FireMontage)**
사격할 때 캐릭터 상체 동작은 Player가 재생하겠습니다. 그런데 발사 판정이 서버에만 있어서, 다른 사람 화면에서는 쐈는지 알 수 없습니다. 그래서 이렇게 제안드립니다.
- Combat: 서버가 발사를 확정한 곳(219줄 NextAllowedFireTime 갱신 바로 뒤)에서 Multicast 호출. 빗나가도 동작은 나와야 해서 명중 판정보다 앞입니다.
- Player: IHBAimProvider에 HandleWeaponFired(UAnimMontage*)를 추가하고, 캐릭터에서 몽타주를 재생
```cpp
UFUNCTION(NetMulticast, Unreliable)
void MulticastWeaponFired();
// _Implementation: EquippedWeapon, WeaponDataAsset 유효성 확인 뒤
if (IHBAimProvider* Provider = Cast<IHBAimProvider>(GetOwner()))
{
	Provider->HandleWeaponFired(EquippedWeapon->WeaponDataAsset->FireMontage);
}
```
연사라 Unreliable이면 충분해 보입니다. 가끔 빠져도 동작만 한 번 안 나오고 피해 판정에는 영향이 없습니다. 총구 화염·사운드도 여기서 재생하실 수 있습니다.
→ 이 방식 괜찮으실까요? 괜찮으시면 인터페이스 함수는 제가 PR로 올리겠습니다.
→ FireMontage 에셋은 Player가 만들어 DA_Weapon_AR에 넣어도 될까요?

**6. 재장전하면 조준 해제**
재장전을 시작하면 조준을 풀기로 했습니다. 재장전 키를 누르면 Player가 조준을 풀고, 재장전 중에는 조준 키를 눌러도 막으려고 합니다. 이를 위해 IHBWeaponHandler의 IsReloading()이 필요합니다.
→ IHBWeaponHandler(StartFire, StopFire, Reload, IsReloading)는 언제쯤 들어올까요? ReloadMontage도 Player가 재생하면 될까요?
````

## 답변 기록

| 받는 사람 | # | 답변 | 받은 날 |
|---|---|---|---|
| Core | 1 | | |
| Core | 2 | | |
| Core | 3 | | |
| Combat | 1 | 단위: VerticalRecoil 도/발, HorizontalRecoilRange ±도, RecoilRecoverySpeed는 FInterpTo InterpSpeed(8.0). 역할 분담 동의 (Combat 계산·전달, Player 시점 반영·복귀). AddRecoil 규격은 기존 구현과 겹치는지 확인 뒤 확정 | 2026-12-22 |
| Combat | 2 | WeaponSocket_R 공통 이름 동의. 캐릭터별로 달라질 수 있으면 캐릭터가 이름을 알려 주는 방식도 고려 | 2026-12-22 |
| Combat | 3 | Types/ 공용 상수 동의. Player PR이 Develop에 병합되면 Combat 쪽 변경도 확인하겠다고 함 | 2026-12-22 |
| Combat | 4 | 보내지 않음. 12/28 PIE에서 발사 막힘이 가끔 나왔으나(138발 중 19발 등) 직접 확인한 결과 큰 이슈가 아니라고 판단 | 2026-12-28 |
| Combat | 5 | PR #13에 반영. 한 발마다 모든 화면에서 `HBWeaponComponent::OnWeaponFired`가 불린다 (`HandleWeaponFired` 대신). 여기에 사격 몽타주를 연결한다. `AddRecoil(Pitch, Yaw, RecoverySpeed)` 규격 확정. 무기는 Combat이 `WeaponSocket_R`에 붙인다 | 2026-12-25 |
| Combat | 6 | 질문을 보내기 전에 PR #12(인터페이스, `State.Player.Reloading` 태그, 머지됨)와 PR #13(구현, 리뷰 대기)이 올라왔다. `Reload()`는 아직 빈 함수. `ReloadMontage`를 누가 재생할지는 미정 | |
