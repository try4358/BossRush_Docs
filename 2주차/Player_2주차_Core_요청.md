# Player 파트(Part 2) 2주차 Core 요청·질문

작성일: 2026-12-16 (수) · 담당: Part 2 Player · 받는 사람: Part 1 Core 담당

`Player_2주차_규격_안건.md`의 안건 중 Core가 상대인 것과 작업 목록 A-4를 디스코드로 보낼 수 있게 정리했다. 디스코드 메시지는 2000자 제한이 있어 두 개로 나눴다. 각 블록 안의 내용을 그대로 복사해 보낸다.

| # | 내용 | 종류 | 필요한 때 | 막히는 작업 |
|---|---|---|---|---|
| 1 | `AHBCharacterBase` 생성자 변경 (안건 3) | 요청 | 이번 주 | E 조준 이동 속도 |
| 2 | `Interfaces/` 파일 추가 담당 (안건 2) | 질문 | 이번 주 | F 사격 입력 전달 |
| 3 | `ECC_WeaponTrace` 이름 정의 (A-4) | 요청 | Combat 사격 코드 전 | 조준점 코드 정리 |
| 4 | 체력 0 연결 주체와 다운 동작 담당 (안건 4) | 질문 | 4주차 전 | G 체력 0 연결 |
| 5 | 조준 상태 bool vs 태그 (안건 1) | 질문 | 3주차 전 | `bIsAiming` 구조 확정 |

안건 1의 Combat(재장전 중 조준 해제 여부), UI(`FOnAimStateChanged` 위치 변경) 질문은 이 메시지에 넣지 않았다. 각 담당에게 따로 보낸다.

## 메시지 1

````
[Player → Core] 2주차 규격 요청·질문 드립니다 (1/2)

**1. AHBCharacterBase 생성자 변경 (안건 3) — 이번 주 요청**
조준 중 이동 속도(450→270)를 이동 예측에 실으려면 Player용 MovementComponent로 교체해야 하는데, 지금 생성자가 FObjectInitializer를 받지 않아서 하위 클래스에서 교체할 수 없습니다.
```cpp
// HBCharacterBase.h
AHBCharacterBase(const FObjectInitializer& ObjectInitializer = FObjectInitializer::Get());
// HBCharacterBase.cpp
AHBCharacterBase::AHBCharacterBase(const FObjectInitializer& ObjectInitializer)
	: Super(ObjectInitializer)
```
기본 인자가 있어서 다른 하위 클래스는 고칠 필요가 없습니다.
→ 이번 주 안에 Develop에 넣을 수 있을까요? 어려우면 조준 속도는 다음 주로 미루겠습니다.

**2. Interfaces/ 파일 추가 담당 (안건 2) — 이번 주 질문**
Player↔Combat을 직접 include하지 않고 인터페이스 두 개로 연결하려고 합니다.
- IHBAimProvider (Player 구현): IsAiming(), GetAimPoint()
- IHBWeaponHandler (Combat 구현): StartFire(), StopFire(), Reload(), IsReloading()
→ Interfaces/에 파일 추가는 누가 할까요? (Core / 각 파트가 자기 것 / 한 명이 추가하고 Core 리뷰)
````

## 메시지 2

````
[Player → Core] (2/2)

**3. ECC_WeaponTrace 이름 정의 — 요청**
DefaultEngine.ini에 WeaponTrace 채널(ECC_GameTraceChannel2)은 있는데, 명세의 ECC_WeaponTrace는 코드에 정의돼 있지 않습니다. 지금은 Player 파일 안에 임시로 정의해서 쓰고 있습니다.
Combat 트레이스 사격도 같은 채널을 쓰니, 각자 정의하지 않게 Types/ 같은 공용 위치에 한 번 정의해 주실 수 있을까요?
```cpp
#define ECC_WeaponTrace ECC_GameTraceChannel2
```

**4. 체력 0 연결 (안건 4) — 질문 (4주차 전까지)**
OnHealthDepleted → AHBGameMode::HandlePlayerHealthDepleted를 잇는 코드가 아직 없습니다.
- Player 캐릭터가 서버 BeginPlay에서 연결하면 될까요? (양쪽에서 연결하면 다운이 두 번 처리될 수 있어서 확인드립니다)
- 다운 판정·전멸은 Core, 다운 중 기어가기 속도(DownedCrawlSpeed)·입력 차단·자세는 Player가 맡는 걸로 나눠도 될까요?

**5. 조준 상태 bool vs 태그 (안건 1) — 질문 (3주차 전까지)**
코어 시스템 규칙 5는 상태를 태그로 통일하는데, Player는 현재 캐릭터에 bIsAiming(bool) 하나를 복제하고 있습니다. 카메라·몸 방향·이동 속도·애니메이션이 모두 캐릭터에서 이 값을 씁니다.
→ 복제는 bool로 하고, 태그가 필요한 곳엔 bIsAiming에서 State.Player.Aiming을 만들어 주는 방식으로 해도 될까요? 태그만 써야 하면 3주차 애니메이션 전에 구조를 바꾸겠습니다.

1·2번이 이번 주 작업에 걸려 있어서 먼저 답 주시면 감사하겠습니다!
````

## 답변 기록

답을 받으면 여기에 적고, `Player_2주차_규격_안건.md`의 "결정" 칸에도 옮긴다.

| # | 답변 | 받은 날 |
|---|---|---|
| 1 | Player가 직접 구현해 Develop 대상 PR을 올려 달라고 함. PR #5로 올림 (`feature/Core/character-base-object-initializer`). 12/21 Core가 같은 변경을 Develop `0e9586e`로 직접 넣고 PR #5는 닫음 | 2026-12-20 |
| 2 | 각 파트가 자기 인터페이스를 추가한다. Player는 `IHBAimProvider`, Combat은 `IHBWeaponHandler` | 2026-12-21 |
| 3 | | |
| 4 | | |
| 5 | 상태 태그(`State.Player.Aiming`)로 하기로 함. 태그를 담는 그릇이 없어 Player가 `AHBCharacterBase`에 구현해 `feature/Core/state-tags`로 올린다 | 2026-12-21 |
