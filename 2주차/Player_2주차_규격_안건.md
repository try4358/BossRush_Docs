# Player 파트(Part 2) 2주차 규격 확정 안건

작성일: 2026-12-11 (금) · 담당: Part 2 Player · 대상 작업: `Player_1주차_작업_목록.md`의 F-4

2주차(12/14 주, ◆ 규격 확정)에 Core, Combat, Loot, UI와 정할 내용이다. "제안"은 Player 파트의 안이며 아직 합의된 것이 아니다.

기준:

- Notion System Spec, 코어 시스템 규칙 (2026-12-11 수정본)
- `Develop` `89dbbd4`, `feature/Core/RushPhaseFlow` `bcfbd2c`, `feature/Combat/Weapon-Data-Actor` `3c3d2c5`
- `feature/Loot/Item-Stat-Types`에는 아직 새 커밋이 없다. "파트별 주간 개발 목표" 문서는 열리지 않아 반영하지 못했다.

## 1. 정할 것 한눈에 보기

| # | 정할 것 | 상대 | 제안 | 필요한 때 |
|---|---|---|---|---|
| 1 | `bIsAiming`을 누가 갖나 | Combat, UI | 캐릭터 | **2주 (바로)** |
| 2 | Player ↔ Combat 연결 방식 | Combat, Core | 인터페이스 2개를 `Interfaces/`에 | **2주 (바로)** |
| 3 | `AHBCharacterBase` 생성자 | Core | `FObjectInitializer`를 받게 변경 | **2주 (바로)** |
| 4 | 체력 0을 GameMode에 알리는 주체 | Core | Player 캐릭터가 연결 | 2주 |
| 5 | 최종 능력치를 캐릭터에 넣는 방식 | Loot | 능력치 컴포넌트가 변경을 방송 | 2주 |
| 6 | 반동을 시점에 적용하는 주체 | Combat | Combat이 값 계산, Player가 적용 | 3주 |
| 7 | 상호작용 대상 찾기와 홀드 | Core, UI | Player가 찾고, Core가 홀드 처리 | 4주 |
| 8 | 사망 시 관전 카메라 | Core | Core가 전환, Player는 카메라 제공 | 5주 전 |

회의 시간이 부족하면 1 ~ 3번부터 정한다. 2주차 작업(카메라·조준, 트레이스 사격)이 여기에 걸려 있다.

## 2. 바로 정해야 하는 것

### 안건 1. `bIsAiming`을 누가 갖나

**문제.** 명세에 조준 상태가 세 군데 나온다.

- System Spec 4.1: "플레이어 캐릭터 / UWeaponComponent"에 `bIsAiming`
- System Spec 5: `FOnAimStateChanged`는 `UWeaponComponent`의 델리게이트
- 코어 시스템 규칙 5: 상태를 bool로 늘리지 않고 `State.Player.Aiming` 태그로 통일

**제안.** `AHBPlayerCharacter`가 복제 변수 `bIsAiming` 하나를 갖는다.

- 카메라, 이동 속도(`ADSSpeedMultiplier`), 애니메이션이 모두 캐릭터에서 이 값을 쓴다. Combat은 탄퍼짐 계산 때 읽기만 하면 된다.
- `FOnAimStateChanged`도 캐릭터로 옮긴다. UI의 바인딩 대상이 바뀐다.
- `State.Player.Aiming` 태그가 필요하면 `bIsAiming`에서 만들어 쓴다. 둘을 따로 저장하지 않는다.

**물어볼 것**

- [ ] Combat: 무기가 조준을 막거나 풀어야 하는 경우가 있나? (예: 재장전 중 조준 해제)
- [x] Core: bool 복제 + 태그 파생으로 가도 되나, 태그만 써야 하나?

**결정:** 코어 시스템 규칙 5에 따라 조준 상태는 `State.Player.Aiming` 상태 태그로 둔다 (2026-12-21). `bIsAiming` bool은 없앤다.

- 태그 그릇(`AHBCharacterBase::StateTags`, 복제)과 `SetStateTag`, `HasStateTag`, `OnStateTagChanged`는 Player가 구현해 Core 브랜치 `feature/Core/state-tags`로 올린다.
- 조준 상태를 가진 곳은 캐릭터(상태 태그)다. Combat·UI·애니메이션은 `IsAiming()`과 `FOnAimStateChanged`로 읽는다.
- 이동 예측용 `FLAG_Custom_0`는 그대로 둔다. 서버에 "조준 중"을 전하는 통로이고, 상태 자체는 태그에 둔다.
- Combat 질문(재장전 중 조준 해제)은 아직 열려 있다.

### 안건 2. Player ↔ Combat 연결 방식

**문제.** 명세 4.4의 `UWeaponComponent`(`StartFire`, `StopFire`, `Reload`)는 아직 어느 브랜치에도 없다. Combat 브랜치에는 `AHBWeaponActor`(`GetMuzzleTransform`)와 `UHBWeaponDataAsset`이 있다.

**제안.** 서로의 클래스를 직접 include하지 않고 `Interfaces/`에 인터페이스 두 개를 둔다. 이름과 시그니처는 초안이다.

```cpp
/** Player 캐릭터가 구현하고 Combat이 읽는다. */
class IHBAimProvider
{
public:
	virtual bool IsAiming() const = 0;

	/** 화면 중앙 1차 트레이스로 찾은 조준 지점. 본인 클라이언트에서만 정확하다. */
	virtual FVector GetAimPoint() const = 0;
};

/** Combat의 무기 컴포넌트가 구현하고 Player가 입력을 넘긴다. */
class IHBWeaponHandler
{
public:
	virtual void StartFire() = 0;
	virtual void StopFire() = 0;
	virtual void Reload() = 0;
	virtual bool IsReloading() const = 0;
};
```

| 단계 | 담당 |
|---|---|
| 사격·재장전 입력 받기 | Player |
| 카메라 → 화면 중앙 1차 트레이스 (`CrosshairTraceDistance`) | Player |
| 총구 → 조준 지점 2차 트레이스, 탄퍼짐, 피해 | Combat |
| 무기 액터 스폰과 손에 붙이기 | Combat (소켓은 Player가 준비) |

**주의.** 카메라 위치는 서버와 클라이언트에서 조금 다를 수 있다. 조준 지점은 클라이언트가 구해서 사격 RPC에 실어 보내는 편이 화면과 맞다. 이 부분은 Combat이 정할 판정 방식(서버 트레이스 / 클라이언트 판정 + 서버 검증)에 따라 달라진다.

**물어볼 것**

- [ ] Combat: 판정 방식은 무엇으로 하나? 서버에도 조준 지점이나 방향이 필요한가?
- [ ] Combat: 무기를 붙일 소켓 이름은? (무기 데이터에는 총구 소켓 `Muzzle`만 있다)
- [ ] Combat: `FireMontage`, `ReloadMontage`는 누가 재생하나? 캐릭터 메시용인가, 무기 메시용인가?
- [ ] Core: `Interfaces/`에 파일을 추가하는 일은 누가 하나?

**결정:** 인터페이스 두 개로 연결한다. Player가 `IHBAimProvider`, Combat이 `IHBWeaponHandler`를 각자 구현한다 (Core 요청 2번 답, 2026-12-21). 사격 동작(`FireMontage`)은 Player가 재생한다. 재장전을 시작하면 조준을 푼다 (2026-12-22, Player 결정. CoD MW 이전 시리즈, Tarkov·BF6의 기본 동작과 같다). "재장전 중 조준 유지"는 나중에 업그레이드·모드로 추가할 수 있게 조건 확인을 한 함수에 모아 둔다.

### 안건 3. `AHBCharacterBase` 생성자 변경 (1주차 A-1)

**문제.** 조준·질주 속도를 이동 예측에 실으려면 `CharacterMovementComponent`를 Player용 하위 클래스로 바꿔야 한다. 그런데 `AHBCharacterBase`에는 기본 생성자만 있어 바꿀 수 없다. Core 브랜치(`bcfbd2c`)에서도 그대로다. 예측 없이 `MaxWalkSpeed`만 바꾸면, 지연이 있을 때 조준을 시작하고 끝내는 순간 클라이언트 위치가 튈 수 있다.

**제안.** Core가 아래처럼 바꾼다. 다른 하위 클래스는 고치지 않아도 된다.

```cpp
AHBCharacterBase(const FObjectInitializer& ObjectInitializer = FObjectInitializer::Get());
```

**물어볼 것**

- [x] Core: 이번 주 초에 Develop에 넣을 수 있나? 늦어지면 Player는 카메라와 조준 상태부터 만들고 조준 속도는 뒤로 미룬다.

**결정:** 제안대로 변경. Core 답변에 따라 Player가 구현해 PR #5로 올림 (2026-12-20). 머지되면 `AHBPlayerCharacter` 생성자에서 `UHBPlayerMovementComponent`로 교체한다.

## 3. 2주차 안에 정할 것

### 안건 4. 체력 0을 GameMode에 알리는 주체

**문제.** `UHBHealthComponent::OnHealthDepleted`의 주석은 "주인 액터가 다운·사망 처리를 연결한다"이고, `AHBGameMode::HandlePlayerHealthDepleted`는 비어 있다. 둘을 잇는 코드가 없다. Core가 2주차에 다운·소생을 만든다.

**제안.** 주인 액터인 `AHBPlayerCharacter`가 서버 `BeginPlay`에서 `OnHealthDepleted`를 받아 `HandlePlayerHealthDepleted(GetController())`를 부른다. 다운 판정은 Core, 다운 중 입력 차단과 자세는 Player가 `OnLifeStateChanged`를 보고 처리한다.

**물어볼 것**

- [ ] Core: 이 연결을 Player가 넣으면 되나? 언제 필요한가?
- [ ] Core: 다운 중 이동 속도(`DownedCrawlSpeed`)와 입력 차단은 Player가 맡는 것이 맞나?

**결정:** 체력 0 연결과 다운·소생 판정은 Core가 `AHBCharacterBase`와 `AHBGameMode`에 구현했다. 다운·소생 중 캐릭터 반응(기어가기 속도, 입력 차단, 자세)은 Player가 맡고, `OnLifeStateChanged` 대신 상태 태그(`State.Player.Downed`, `State.Player.Reviving`)를 보고 처리한다 (2026-12-28 정리).

### 안건 5. 최종 능력치를 캐릭터에 넣는 방식

**문제.** `EHBStat`에 `MaxHP`, `MoveSpeed`가 있고 "최종 계산은 Loot의 능력치 컴포넌트 한 곳에서만 한다"고 돼 있다. 지금 캐릭터는 `DA_Player_Default`의 값을 바로 쓴다.

**제안.**

- 기본값은 `DA_Player_Default`, 보너스와 최종값 계산은 능력치 컴포넌트가 맡는다.
- 능력치 컴포넌트가 값이 바뀌면 방송하고, 캐릭터가 받아 `MaxHP`와 이동 속도에 적용한다.
- 조준·질주 배율은 능력치가 적용된 속도에 Player가 곱한다.

**물어볼 것**

- [ ] Loot: 컴포넌트를 캐릭터에 붙이나, PlayerState에 붙이나? (PlayerState면 리스폰 뒤에도 남는다)
- [ ] Loot: `MoveSpeed`는 걷기 속도인가, 걷기·질주 공통 배율인가?
- [ ] Core·Loot: 러시 중 `MaxHP`가 바뀌면 현재 체력은 어떻게 하나?

**결정:**

## 4. 방향만 정해 둘 것

### 안건 6. 반동을 시점에 적용하는 주체 (3주차)

**문제.** 반동 수치(`VerticalRecoil`, `HorizontalRecoilRange`, `RecoilRecoverySpeed`)는 무기 데이터에 있고, 시점 회전은 Player가 다룬다.

**제안.** Combat이 한 발마다 반동량을 계산해 Player에 넘기고, Player가 시점에 더하고 회복까지 처리한다. 마우스 입력과 회복이 한곳에서 계산돼야 플레이어가 직접 반동을 눌러 잡은 만큼을 회복에서 뺄 수 있다. 본인 클라이언트에서만 실행한다.

`IHBAimProvider`에 `AddRecoil(float Pitch, float Yaw, float RecoverySpeed)`를 추가하는 안이다.

**물어볼 것**

- [x] Combat: 이렇게 나눠도 되나?
- [x] Combat: `VerticalRecoil` 1.2의 단위는 도(°)인가? 명세에 단위가 없다.

**결정:** 제안대로 나눈다. Combat은 무기별 반동 설정을 관리하고 한 발마다 시점 변화량을 넘긴다. Player는 카메라 시점 반영과 복귀를 맡는다 (2026-12-22, Combat 답). 단위: `VerticalRecoil`은 한 발당 위로 올라가는 각도(도), `HorizontalRecoilRange`는 좌우 랜덤 범위(±도), `RecoilRecoverySpeed`는 `FInterpTo`의 InterpSpeed (8.0). `AddRecoil` 규격은 기존 구현과 겹치는지 확인한 뒤 확정한다 (미정).

### 안건 7. 상호작용 대상 찾기와 홀드 (4주차)

**문제.**

- `RequestInteract(AActor*)`에 넘길 대상을 누가 찾는지 정해지지 않았다.
- 소생은 4초 홀드이고 Core가 처리한다고 돼 있지만, `RequestInteract`는 한 번 누르는 요청뿐이다. 키를 뗐을 때 알릴 함수가 없다.
- 거리 기준 `MaxInteractDistance`(300)는 `DA_GameRules`에 있고 이 에셋은 GameMode만 들고 있다. GameMode는 서버에만 있어서 클라이언트가 대상을 찾을 때 읽을 수 없다.

**제안.**

- Player가 본인 클라이언트에서 대상을 찾고 `CanInteract`로 거른 뒤, 대상이 바뀔 때 방송한다. UI는 `GetInteractionText`로 안내를 띄운다.
- Core가 홀드 중단 요청(예: `StopInteract()`)을 추가한다. 시간, 거리, 피격 취소는 서버가 판정한다.
- Core가 클라이언트에서도 게임 규칙을 읽을 방법을 만든다 (예: GameState가 `GameRules`를 참조).
- 다운된 캐릭터의 `IHBInteractable`은 Player가 구현하고, 소생 완료는 `AHBGameMode::RevivePlayer`에 맡긴다.

**물어볼 것**

- [ ] Core: 홀드 중단 함수와 게임 규칙 접근 방법을 추가할 수 있나?
- [ ] UI: 안내 문구와 소생 진행률에 필요한 값은 무엇인가?

**결정:** 대상 찾기는 Player가 본인 클라이언트에서 한다. 홀드 중단(`RequestStopInteract`), 소생 대상(`AHBCharacterBase`의 `IHBInteractable`), 시간·거리·피격 취소 판정은 Core가 구현했다 (2026-12-28 정리).

- 아직 열려 있음: 클라이언트가 `MaxInteractDistance`를 읽는 방법 (4주차 C-2), 소생 진행률 (`4주차/Player_4주차_디스코드_요청.md`의 Core 2번, UI 1번).

### 안건 8. 사망 시 관전 카메라 (5주차 v0.1 판정 전)

**문제.** 코어 시스템 규칙 1.1은 사망한 플레이어가 관전 카메라로 바뀐다고만 적었고 담당이 없다.

**제안.** 누구를 볼지 정하고 전환하는 것은 생존 상태를 아는 Core(`AHBPlayerController`)가 맡는다. Player는 다른 사람이 봐도 자연스러운 카메라를 제공한다. v0.1에서는 살아 있는 동료를 따라가는 카메라 하나만 만든다.

**물어볼 것**

- [ ] Core: 이렇게 나눠도 되나?
- [ ] 관전 대상을 바꾸는 키를 v0.1에 넣나?

**결정:**

## 5. 따로 확인할 것

- [ ] **`BP_HBGameMode` 담당 (1주차 A-2).** push된 브랜치에는 아직 없다. 생기면 `DefaultPawnClass`를 `BP_HBPlayerCharacter`로 지정하고, 테스트용 `BP_HBGameMode_PlayerTest`는 정리한다.
- [ ] **질주의 범위.** 4주차 "질주·소생 동작"이 질주 기능 전체인지 애니메이션만인지. 기능이 더 일찍 필요하면 안건 3도 그만큼 급해진다.
- [ ] **점프 높이.** 데이터 명세에 필드가 없어 엔진 기본값(420)을 쓰고 있다. 필드를 추가할지 정한다.

## 6. 결정 뒤 할 일

- [ ] 이 문서의 "결정" 칸을 채운다.
- [ ] System Spec 4.1, 4.4, 5의 조준·무기 항목을 결정에 맞게 고쳐 달라고 요청한다.
- [ ] 안건 1 ~ 3의 결과로 2주차 작업 목록을 쓴다.
