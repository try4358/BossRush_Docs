# Player 파트(Part 2) 2주차 남은 작업

작성일: 2026-12-20 (일) · 담당: Part 2 Player

`Player_2주차_작업_목록.md`에서 2주차가 끝날 때까지 하지 못한 일을 모았다. 3주차 작업 목록에 옮겨 담을 때 이 문서를 기준으로 한다.

기준:

- `BossRush` `feature/Player/camera-aim` `199f3e3`, PR #4 (열림), PR #5 (열림)
- `Player_2주차_Core_요청.md`의 답변 기록, `Player_2주차_규격_안건.md`의 "결정" 칸

## 1. 한눈에 보기

| 작업 | 내용 | 막힌 이유 | 다음에 할 일 |
|---|---|---|---|
| E-4 | Player 캐릭터 이동 컴포넌트 교체 | PR #5 머지 대기 | 머지되면 바로 |
| E-3 | 조준 상태 전달 경로를 이동 플래그 하나로 | E-4 뒤 | E-4와 같이 |
| H-6 | 지연 넣고 조준 이동 확인 | E-4 뒤 | E-4와 같이 |
| F-1 | `IA_Fire`, `IA_Reload` 입력 에셋 | 끝남 (12/20, `a1e055e`) | 바인딩은 F-3에서 |
| F-3 | 사격·재장전 입력을 무기로 전달 | Combat `IHBWeaponHandler` 없음 | Combat에 일정 확인 |
| G-1, G-2 | 체력 0을 GameMode에 연결 | 안건 4 답변 없음, `UHBHealthComponent::ApplyDamage` TODO(Core) | Core 답변 확인 |
| A-1 ~ A-3 | 안건 1, 2, 4 ~ 8 결정 | 답변 기록 없음 | 답변 확인 후 "결정" 칸 기록 |
| A-5 | System Spec 반영 요청 | 결정이 모여야 함 | A 이후 |
| I-2 | 헤더 변경 후 에디터 닫고 빌드 | 지켰는지 기록이 없음 | 다음 커밋부터 확인 |
| I-3 | PR #4 승인·머지 | 리뷰 대기 | 리뷰 요청 확인 |
| I-4 | Notion 개발일지 | 작성 여부를 여기서 확인하지 못함 | 확인 |
| I-5 | 3주차 작업 목록 | 끝남 | `3주차/Player_3주차_작업_목록.md` |

## 2. 조준 이동 속도 (E, H-6)

PR #5 (`AHBCharacterBase` 생성자가 `FObjectInitializer`를 받게 변경)가 Develop에 머지된 뒤 한다. 그전에는 `UHBPlayerMovementComponent`가 캐릭터에 붙지 않아 조준 중에도 속도가 450 그대로다.

- [x] **E-4.** (12/21: PR #4가 이미 머지되어 Develop에서 `feature/Player/aim-movement`를 새로 땄다. 3주차 A-1) `feature/Player/camera-aim`에 `origin/Develop`을 병합하고 `AHBPlayerCharacter` 생성자를 바꾼다.
  ```cpp
  // HBPlayerCharacter.h
  AHBPlayerCharacter(const FObjectInitializer& ObjectInitializer);
  // HBPlayerCharacter.cpp
  AHBPlayerCharacter::AHBPlayerCharacter(const FObjectInitializer& ObjectInitializer)
  	: Super(ObjectInitializer.SetDefaultSubobjectClass<UHBPlayerMovementComponent>(ACharacter::CharacterMovementComponentName))
  ```
  교체한 뒤 `BP_HBPlayerCharacter`를 열어 이동 컴포넌트 값과 메시 설정이 그대로인지 확인한다.
- [x] **E-3.** (12/21 삭제) 이동 플래그(`FLAG_Custom_0`)로 서버가 조준 여부를 알게 되면 `Server_SetAiming` RPC를 지운다 (`HBPlayerCharacter.cpp:197`, `:334`). `bIsAiming` 복제와 `FOnAimStateChanged` 방송이 계속 되는지 본다.
- [x] **H-6.** (12/21 통과: `p.VisualizeMovement 1`에서 조준 시 Max 450 → 270, `p.NetShowCorrections 1`에서 보정 없음) 리슨 서버 2인 PIE, 콘솔 `NetEmulation.PktLag 100`. 조준을 시작하고 끝낼 때 위치가 튀지 않고 속도가 270인지 본다.
- [ ] ~~PR #4 본문의 "아직 연결되지 않은 부분"에서 이동 컴포넌트 항목을 고친다.~~ PR #4가 이미 머지되어 새 PR 본문에 적는다.

## 3. 사격 입력 (F)

- [x] **F-1.** `Content/Player/Input/IA_Fire`, `IA_Reload` (Digital bool)를 만들어 `IMC_Default`(마우스 왼쪽, R)와 `DA_PlayerInput`의 `FireAction`, `ReloadAction`에 연결한다. 슬롯은 `HBPlayerInputConfig.h`에 이미 있다. Combat 답을 기다리지 않고 할 수 있다.
- [ ] **F-3.** Combat의 `IHBWeaponHandler`(`StartFire`, `StopFire`, `Reload`, `IsReloading`)가 추가되면 입력을 넘긴다. 무기가 없으면 아무 일도 하지 않는다.
  - 지금 Combat의 `UHBWeaponComponent`에는 `RequestFireSingleShot()`만 있다. 인터페이스 없이 직접 부르지 않는다 (Player ↔ Combat 직접 include 금지, 안건 2).

## 4. 체력 0 연결 (G)

- [ ] **G-1.** 안건 4 답변을 받은 뒤, 서버 `BeginPlay`에서 `HealthComponent->OnHealthDepleted`를 받아 `AHBGameMode::HandlePlayerHealthDepleted(GetController())`를 부른다. 받는 함수는 `UFUNCTION()`.
- [ ] **G-2.** Core가 `UHBHealthComponent::ApplyDamage`(체력 차감, `OnHealthDepleted` 방송)를 구현한 뒤 실제로 불리는지 본다.
  - 12/20 확인: `L_Test_Combat`에서 `BP_HBPlayerCharacter`를 쏘면 `AHBCharacterBase::ApplyDamage`까지 피해가 도착하고 `HealthComponent`도 유효하다. 체력 차감 코드가 없어 `CurrentHP`는 100 그대로다.

## 5. 규격 정리 (A)

`Player_2주차_Core_요청.md` 답변 기록:

| # | 내용 | 상태 |
|---|---|---|
| 1 | `AHBCharacterBase` 생성자 | 기록함. Player가 구현해 PR #5 |
| 2 | `Interfaces/` 파일 추가 담당 | 기록 없음. PR #4 본문에는 "Core 허락을 받아 `IHBAimProvider` 추가"라고 적혀 있어, 받은 답을 옮기기만 하면 될 수 있다 |
| 3 | `ECC_WeaponTrace` 공용 정의 | 기록 없음. Combat은 `HBWeaponComponent.cpp` 안에 `WeaponTraceChannel = ECC_GameTraceChannel2`를 따로 두고 있다 |
| 4 | 체력 0 연결 주체, 다운 동작 담당 | 기록 없음 (4주차 전까지) |
| 5 | 조준 상태 bool vs 태그 | 기록 없음 (3주차 전까지, 애니메이션 시작 전에 필요) |

- [ ] 2 ~ 5번 답을 받았는지 확인하고 답변 기록과 `Player_2주차_규격_안건.md`의 "결정" 칸에 옮긴다.
- [ ] 안건 1의 Combat 질문(재장전 중 조준 해제 여부)과 UI 질문(`FOnAimStateChanged` 위치)을 보냈는지 확인한다.
- [ ] 안건 5 ~ 8 (능력치 반영, 반동, 상호작용, 관전 카메라)은 방향만이라도 정한다. 안건 6 반동은 3주차 작업이다.
- [ ] 결정이 모이면 System Spec 4.1, 4.4, 5 반영을 요청한다 (A-5).

## 6. 마무리 (I)

- [ ] **I-3.** PR #4 리뷰어와 승인 상태를 확인한다. 지금 리뷰 요청과 승인이 없다.
- [ ] **I-4.** Notion 개발일지를 썼는지 확인한다.
- [x] **I-5.** 3주차 작업 목록을 쓴다 (`3주차/Player_3주차_작업_목록.md`). 이 문서의 2 ~ 5절과 원래 3주차 일정(사격 자세·애니메이션, 안건 6 반동)을 합친다.
