# Player 파트(Part 2) 3주차 작업 목록

작성일: 2026-12-20 (일) · 담당: Part 2 Player · 기간: 12/21 (월) ~ 12/25 (금)

이번 주 목표는 개발 일정의 **"사격 자세·애니메이션" (3주, v0.1)** 이다. 2주차에서 넘어온 일(`2주차/Player_2주차_남은_작업.md`)도 같이 한다.

기준:

- `BossRush` `feature/Player/camera-aim` `199f3e3`, PR #4 (열림), PR #5 (열림)
- `2주차/Player_2주차_남은_작업.md`, `2주차/Player_2주차_규격_안건.md` (이하 "안건 N")
- `에셋_후보_목록.md` 2절 (애니메이션 보충)

**확인하지 못한 것**: Notion 일정의 3주차 Player 항목 본문과 "파트별 주간 개발 목표" 문서는 읽지 못했다. 6절의 완료 기준은 내가 잡은 안이다. 12/25 (금)은 성탄절이지만 작업하기로 했다 (12/23 변경, 실제 작업일 5일).

## 1. 시작할 때 상태

| 항목 | 상태 | 이번 주 영향 |
|---|---|---|
| PR #4 (카메라·조준) | 열림, 리뷰·승인 없음 | 머지돼야 애니메이션 브랜치를 Develop에서 딸 수 있다 (B-1) |
| PR #5 (`AHBCharacterBase` 생성자) | 열림 | 머지돼야 조준 이동 속도(A-1)를 연결할 수 있다 |
| 애니메이션 에셋 | 프로젝트에는 템플릿 `Characters/Mannequins`의 기본 이동(`BS_MM_WalkRun`, `MM_Idle` 등)과 `ABP_Manny`뿐이다. 소총 자세, 스트레이프, 에임 오프셋은 없다 | 에셋부터 가져와야 한다 (C) |
| `BP_HBPlayerCharacter` | 메시 `SKM_Manny`, 애님 `ABP_Manny` (템플릿) | Player용 AnimInstance로 바꾼다 (D) |
| Combat `IHBWeaponHandler` | 없다 | 사격 입력 전달(F-3)과 사격 중 몸 방향(F)이 막혀 있다 |
| 무기 붙이기 | Combat `AHBWeaponActor`는 메시와 `MuzzleSocketName`만 있다. 캐릭터 손 소켓은 아직 없다 | 소켓 이름을 Combat과 맞춘다 (G) |
| 반동 수치 | `UHBWeaponDataAsset`에 `VerticalRecoil` 1.2, `HorizontalRecoilRange` 0.6, `RecoilRecoverySpeed`. 단위가 명세에 없다 | 안건 6이 정해져야 H를 한다 |
| 안건 1, 2, 4 ~ 8 | "결정" 칸 비어 있음 | A-2에서 확인 |

## 2. 막힌 것과 막히지 않은 것

| 작업 | 결정이나 다른 파트를 기다려야 하나 |
|---|---|
| A-1. 조준 이동 속도 연결 | 12/21 풀림. 생성자 변경이 Develop `0e9586e`에 들어갔다 (PR #5는 닫힘). 12/21 완료 |
| C. 애니메이션 에셋 | 아니다. 바로 시작한다 |
| D. AnimInstance, 이동 블렌드 | 아니다. 조준 상태는 `IsAiming()`으로 읽어 태그 전환(A-5)과 상관없게 한다 |
| E. 에임 오프셋 | 아니다 |
| F. 사격 자세 | **일부.** 사격 입력이 무기까지 가려면 Combat `IHBWeaponHandler` (안건 2) |
| G. 무기 소켓 | **일부.** 소켓 이름과 위치를 Combat과 맞춘다. 스켈레톤이 공용 폴더에 있다 |
| H. 반동 | **그렇다.** 안건 6 (Combat), `IHBAimProvider` 함수 추가 허락 (Core) |

C, D, E만으로 이번 주 목표(사격 자세·애니메이션)의 핵심은 끝낼 수 있다.

## 3. 작업 목록

### A. 2주차에서 넘어온 것

- [x] **A-1. 조준 이동 속도 연결 (PR #5 머지 뒤).** `2주차/Player_2주차_남은_작업.md` 2절 순서대로 한다.
  - 12/21: Core가 같은 생성자 변경을 Develop `0e9586e`로 직접 넣고 PR #5를 닫았다. `feature/Player/anim`에 Develop을 병합했으니(`1561c76`) 바로 할 수 있다. A-5 Player 쪽과 같이 한다.
  - 12/21 완료: A-5와 나눠 먼저 했다. 애니메이션 에셋 브랜치와 섞지 않게 Develop `9865fb2`에서 `feature/Player/aim-movement`를 땄다. 생성자 교체, `Server_SetAiming` 삭제, 빌드 확인. 2인 PIE + `PktLag 100`에서 `p.VisualizeMovement 1`로 조준 시 Max 450 → 270, `p.NetShowCorrections 1`로 보정 없음을 확인했다. PR #10 (`ddc479f`), 리뷰어 HANSS-ExDB.
  - E-4: `AHBPlayerCharacter` 생성자에서 `SetDefaultSubobjectClass<UHBPlayerMovementComponent>(ACharacter::CharacterMovementComponentName)`
  - E-3: `Server_SetAiming` RPC 제거, 조준 상태는 이동 플래그 하나로
  - H-6: `NetEmulation.PktLag 100`에서 조준 시작·해제 때 위치가 튀지 않고 속도가 270
- [ ] **A-2. 답변 정리.** Core 요청 2 ~ 5번 답을 받았는지 확인하고 답변 기록과 안건 "결정" 칸에 옮긴다.
  - 12/21: 2번은 답을 받았다. 5번(조준 bool vs 태그, 안건 1)은 상태 태그로 정했다 (A-5). 3, 4번은 디스코드로 다시 묻는다.
  - 안건 1 Combat 질문 (재장전 중 조준 해제)을 보냈는지 확인한다. F의 사격 자세와 겹친다.
- [x] **A-3. 입력 에셋 `IA_Fire`, `IA_Reload` (2주차 F-1).** 12/20에 끝냄 (`a1e055e`). 바인딩은 F-3에서 한다.
- [x] **A-4. PR #4 리뷰 대응과 머지.** 12/21 PR #4, #5에 리뷰어(HANSS-ExDB) 지정. 12/21 PR #4 승인·머지 (`5a5e82a`). PR #5는 같은 변경이 Develop `0e9586e`에 먼저 들어가 닫힘.
- [x] **A-5. 조준 상태를 상태 태그로 전환.** 안건 1 결정 (12/21).
  - [x] 태그 그릇: `AHBCharacterBase`에 복제되는 `StateTags`와 `SetStateTag`, `HasStateTag`, `OnStateTagChanged`. Core 파일이라 `feature/Core/state-tags` 브랜치에서 Develop으로 PR, 리뷰어 HANSS-ExDB. 12/21 구현, 빌드 확인, PR #5와 충돌 없음. PR #6 (`0c5b0fd`) 12/21 승인·머지 (`1c9b5fd`).
  - [x] Player 쪽 (그릇이 머지된 뒤, A-1과 같이): `bIsAiming`·`OnRep_IsAiming`·복제 등록 삭제, `IsAiming()`은 `HasStateTag(State_Player_Aiming)`, `SetAiming()`은 `SetStateTag`, `OnStateTagChanged`에서 카메라·몸 방향 적용과 `OnAimStateChanged` 방송, `UpdateCamera()`는 `IsAiming()`.
    - 12/22: `feature/Player/anim`에 Develop 병합(`21983b3`) 뒤 작성, 빌드·PIE 확인, `59a7919`.
  - [x] 본인 클라이언트는 서버에서 늦게 온 Aiming 값을 거른다 (예전 `COND_SkipOwner` 역할).
    - 12/22 구현 방식: 원격 클라이언트의 본인 화면은 태그를 직접 바꾸지 않는다. `IsAiming()`은 이동 컴포넌트 `WantsToAim()`을 돌려주고, `SetAiming()`이 입력이 바뀔 때 바로 화면에 반영한다. `OnStateTagChanged`는 이 경우 Aiming 변경을 무시한다. 태그를 본인 화면에서도 바꾸면, 서버의 늦은 값이 남아 있을 때 `SetStateTag`가 "같은 값"으로 보고 넘어가 화면이 안 바뀌는 문제가 있어서다.
    - 그래서 본인 클라이언트에서 `HasStateTag(State_Player_Aiming)`은 서버 값이라 늦을 수 있다. 조준 여부는 `IsAiming()`으로 읽는다.
    - 서버가 조준을 강제로 풀어야 하는 상태(다운 등)는 본인 클라이언트의 `CanAim()`에서도 막아야 한다 (4주차).
  - [x] 재장전하면 조준 해제 (12/22 결정): `IA_Reload` Started에 `Input_ReloadStarted` 연결. 조건은 `CanAim()`, `CanAimWhileReloading()`(지금은 false) 한 곳에 모았다. `IsReloading()`은 `IHBWeaponHandler`가 들어올 때까지 false.
  - [x] 확인: 2인 PIE에서 조준 키를 빠르게 연타해도 조준이 풀렸다 돌아오지 않는다. (12/22 PIE 확인, `59a7919`)

### B. 브랜치

- [x] **B-1.** PR #4가 머지되면 `git fetch origin` 뒤 `git switch -c feature/Player/anim origin/Develop`.
  - 머지가 늦으면 `feature/Player/camera-aim`에서 딴다. 머지된 뒤 Develop을 병합한다.
  - 12/21: PR #4가 머지되지 않아 `feature/Player/camera-aim` `a1e055e`에서 땄다. 같은 날 PR #4, #6이 머지되어 `origin/Develop`을 병합했다 (`1561c76`, 충돌 없음, 빌드 확인).
- [x] **B-2.** 첫 push는 `git push -u origin feature/Player/anim`.

### C. 애니메이션 에셋 준비

`에셋_후보_목록.md`의 권장 순서대로 v0.1은 UE5 마네킹 + Lyra 애니메이션으로 만든다. Lyra 마네킹은 우리 템플릿 마네킹과 뼈 구조가 같지만 스켈레톤 에셋이 따로 있어서, 가져온 뒤 우리 `SK_Mannequin`용으로 리타겟한다 (뼈 구조가 같아 자동 리타겟으로 된다). 외형 교체는 v0.1 뒤에 정한다 (후보: `에셋_후보_목록.md` 1-1절).

- [x] **C-0. Lyra 임시 프로젝트.** (12/21: `E:\Unreal_Projects\portfolio\LyraStarterGame`) Launcher Fab 라이브러리에서 **Lyra Starter Game**(Epic, 무료)을 UE 5.5로 Create Project 한다. BossRush 폴더 바깥에 두고 레포에 넣지 않는다. "Lyra Animation Sequences Only"(개인 판매자, FBX)는 스켈레톤이 적혀 있지 않아 쓰지 않는다 (12/20 확인).
- [x] **C-1. 필요한 애니메이션만 가져온다.** Lyra 프로젝트에서 소총 기준으로 아래만 골라 Migrate로 BossRush `Content`에 넣고, **Retarget Animations**(Source: Lyra `SKM_Manny`, Target: 우리 `SKM_Manny`, 리타겟터 자동 생성)로 `/Game/Player/Animations/`에 복사본을 만든다. 순서는 `에셋_후보_목록.md` 2절 "가져오는 방법".

  | 용도 | 필요한 것 |
  |---|---|
  | 평상시 이동 | 소총 든 Idle, Jog 앞 (방향 회전형) |
  | 조준 이동 | 소총 조준 Idle, 걷기 4방향 (앞, 뒤, 좌, 우. Lyra에는 대각선이 없다) |
  | 에임 오프셋 | 조준 자세 포즈 (위·중앙·아래 × 좌·중앙·우) |
  | 점프 | 소총 든 점프 시작, 공중, 착지 |
  | 사격 | 소총 사격 (추가 동작, Additive) 1개 |

  12/21 결과 (`f7d9788`, 33개, 12MB):
  - 이동 `MM_Rifle_Idle_Hipfire`, `Jog_Fwd`, `Idle_ADS`, `Walk_Fwd/Bwd/Left/Right`
  - 점프 `MM_Rifle_Jump_Start`, `Start_Loop`, `Apex`, `Fall_Loop`, `Fall_Land`, `RecoveryAdditive`
  - 에임 오프셋 `MM_Rifle_Idle_ADS_AO_*`, `MM_Rifle_Idle_Hipfire_AO_*` 각 9개 (CC, CU, CD, LC, LU, LD, RC, RU, RD)
  - 사격 `MM_Rifle_Fire` (Mesh Space Additive), 재장전 `MM_Rifle_Reload` (재장전 작업 때 쓰려고 같이 가져옴)
  - 리타겟한 AO 포즈 16개의 기준 자세가 원본 `00_Migrate/..._AO_CC`를 가리켰다. 원본 CC를 지울 때 Replace References로 복사본 CC로 바꿨다.
  - 노티파이, AnimModifier, `LyraGame` 참조는 복사본에 남지 않았다.

- [x] **C-2. 폴더.** `Content/Player/Animations/`에 둔다. 공용 `Characters/Mannequins/` 폴더에는 넣지 않는다.
- [x] **C-3. 정리와 용량 확인.** (12/21: 원본 31개가 에디터 재시작 뒤에도 "메모리 참조"로 지워지지 않아, 디스크 참조가 없는 것을 확인하고 에디터를 닫은 채 `00_Migrate/`, `Characters/Heroes/`를 지웠다.) Migrate로 들어온 Lyra 폴더(`Content/Characters/Heroes/` 등)를 지우고 `Content`에서 Fix Up Redirectors. `git status`에 `Content/Player/Animations/`만 남는지 본다. 쓰지 않는 시퀀스는 지운다. 큰 바이너리는 `[Asset]` 커밋으로 따로 올린다.

### D. AnimInstance와 이동 블렌드

- [x] **D-1. `UHBPlayerAnimInstance` (C++).** 12/22 완료 (`b86a6a5`). `Direction`은 `AnimGraphRuntime` 모듈 없이 `UnrotateVector(...).Rotation().Yaw`로 직접 계산 (Build.cs 변경 안 함). 참조 캐싱은 `CacheOwnerReferences()`로 분리. `Source/BossRush/Player/HBPlayerAnimInstance.h/.cpp`. `NativeUpdateAnimation`에서 캐릭터와 이동 컴포넌트를 읽어 아래 값을 채운다. 애님 그래프는 이 값만 읽는다.

  | 값 | 출처 |
  |---|---|
  | `GroundSpeed` | 속도의 XY 크기 |
  | `Direction` | `UKismetAnimationLibrary::CalculateDirection(Velocity, ActorRotation)` (-180 ~ 180) |
  | `bIsAiming` | 캐릭터 `IsAiming()` (상태 태그 `State.Player.Aiming`. 복제값이라 다른 사람 화면에서도 맞다) |
  | `bIsFalling` | 이동 컴포넌트 `IsFalling()` |
  | `AimPitch`, `AimYaw` | `GetBaseAimRotation()`과 액터 회전의 차이 (E에서 사용) |

  - 다른 사람 캐릭터에서는 `GetBaseAimRotation()`이 엔진이 복제하는 `RemoteViewPitch`를 쓴다. 따로 복제하지 않는다.
  - `Build.cs`에 `AnimGraphRuntime`이 없으면 `CalculateDirection` 때문에 추가가 필요할 수 있다. `BossRush.Build.cs`는 Core 담당이라 필요하면 요청한다.
- [x] **D-2. `ABP_HBPlayer`.** 12/22 완료 (`ebf33de`). AnimGraph는 임시로 `MM_Rifle_Idle_Hipfire` 하나. 2인 PIE에서 `DisplayAll HBPlayerAnimInstance <변수>`로 값 확인 (서버에서 본 클라이언트 캐릭터는 `AimYaw`가 바뀌고, 다른 클라이언트에서는 0). `UHBPlayerAnimInstance`를 부모로 `Content/Player/Animations/ABP_HBPlayer`를 만들고, `BP_HBPlayerCharacter`의 Anim Class를 바꾼다.
- [x] **D-3. 이동 블렌드 스페이스.** 12/22 완료 (`9918c13`).
  - `BS_Player_Rifle_Jog`: 평상시. 몸이 이동 방향을 보므로 `GroundSpeed`(0 ~ 450) 1축.
  - `BS_Player_Rifle_Strafe`: 조준 중. `Direction`(-180 ~ 180) × `GroundSpeed`(0 ~ 270) 2축. 4방향(앞·뒤·좌·우) 샘플을 넣고 대각선은 블렌드로 만든다.
  - 스테이트 머신: `Locomotion`(평상시 ↔ 조준은 `bIsAiming`으로 블렌드) → `Jump`(시작, 공중, 착지).
  - 2주차 D-4에서 적어 둔 "옆·뒤로 걸을 때 발 미끄러짐"이 여기서 없어져야 한다.
  - 12/22 구성: `Locomotion` 안에 `Ground`(Blend Poses by bool, 0.2초), `JumpStart`, `FallLoop`, `Land`. Strafe는 Direction 축 Wrap Input, Idle_ADS를 속도 0 줄 다섯 칸 모두에, Walk_Bwd를 ±180 양쪽에.
  - **알려진 문제: 착지 동작이 늦어 보인다.** Lyra `MM_Rifle_Jump_Fall_Land`는 땅에 닿기 전부터 재생하도록(Distance Matching) 만든 동작이라, 땅에 닿은 순간 시작하면 앞부분의 공중 자세가 지나간 뒤에 무릎이 굽는다. v0.1에서는 그대로 둔다. 다듬을 때 방법: (1) `Land` 시퀀스 플레이어 Start Position·Play Rate, (2) Lyra처럼 착지를 짧게 쓰고 `RecoveryAdditive`를 얹기, (3) Distance Matching (Animation Locomotion Library 플러그인, `.uproject` 변경이라 Core PR).
- [x] **D-4. 발 미끄러짐 조정.** 12/23 완료 (`0802190`). 재생 속도를 Jog 0.75, Walk 0.9로 조정. 블렌드 스페이스 샘플 속도를 실제 이동 속도(450, 270)에 맞춘다. 맞지 않으면 애니메이션 재생 속도를 조정한다.

### E. 에임 오프셋 (상하 조준 각도)

- [x] **E-1. `AO_Player_Rifle`.** 12/25 완료 (`9d182bc`). `AimPitch`(-90 ~ 90) × `AimYaw`(-90 ~ 90). C-1의 조준 포즈 9개를 넣는다. 포즈는 Additive(Mesh Space)로 설정한다.
- [x] **E-2. 애님 그래프에 연결.** 12/25 완료 (`9d182bc`). Locomotion 결과 위에 에임 오프셋을 얹는다. 평상시에도 위아래를 볼 때 상체가 따라가게 할지, 조준 중에만 할지는 해 보고 정한다 (기본안: 둘 다 적용, 평상시는 Yaw를 0으로).
- [x] **E-3. 다른 사람 화면 확인.** 12/25 완료. 상대가 위아래를 볼 때 상체가 따라 움직인다. `RemoteViewPitch`는 압축돼 복제되므로 약간 끊겨 보이면 AnimInstance에서 보간한다.

### F. 사격 자세

- [x] **F-1. 사격 중 몸 방향.** 12/25 완료 (`cc799cf`, `6fea805`). 조준하지 않고 쏴도(허리 사격) 몸이 카메라 방향을 보게 한다. 2주차 D-4의 조준 중 회전 설정을 "조준 중이거나 사격 중"으로 넓힌다. 사격을 멈추고 잠시 뒤 원래대로 돌린다.
  - 사격 입력이 Combat까지 가는 것(2주차 F-3)은 `IHBWeaponHandler`가 필요하다. 그전에는 `IA_Fire` 입력만 받아 몸 방향만 바꿔 둔다.
  - 서버와 본인 클라이언트에서 똑같이 적용해야 위치 보정이 생기지 않는다. 사격 중 상태도 조준처럼 이동 플래그(`FLAG_Custom_1` 후보)로 실을지 정한다. 4주차 질주가 `FLAG_Custom_1`을 쓰기로 했으니 번호를 다시 정한다.
  - 12/25 코드 작성, 빌드·PIE 확인 (`cc799cf`): 이동 플래그는 `FLAG_Custom_2`. 상태 태그 `State.Player.FireStance`(사격 자세, `Types/` 파일이라 Core 리뷰 필요). 키를 뗀 뒤 `FireStanceHoldTime` 0.5초 유지.
  - 12/25 4방향 Jog (`6fea805`): Lyra `MM_Rifle_Jog_Bwd/Left/Right`를 리타겟하고 `BS_Player_Rifle_JogStrafe` 추가. `Ground` 안에 `FireLocomotion`(Idle, Move)을 두고, Move의 Start Position을 방향별로 준다 (WA 0.14, SD 0.98, 그 외 앞쪽 0.2, 나머지 0.05).
  - **알려진 문제: 사격 자세로 WA·SD 출발할 때 딛고 있는 발이 조금 끌려간다.** 서 있을 때와 뛸 때의 발 위치가 달라서다. v0.1에서는 그대로 둔다. 다듬을 때 방법: (1) Lyra 출발 동작 `MM_Rifle_Jog_*_Start` 추가, (2) 발 IK로 고정. 착지 동작(D-3)과 같이 한다.
- [x] **F-2. 사격 동작.** 12/28 완료 (`feature/Player/weapon`). 사격할 때 C-1의 Additive 사격 애니메이션을 상체에 재생한다 (Layered Blend per Bone, `spine_01` 위). `MM_Rifle_Fire`는 Mesh Space Additive라 `Apply Mesh Space Additive` 노드로 얹는다. 몽타주를 누가 재생할지(무기 발사 이벤트를 Player가 받나, Combat이 부르나)는 Combat과 맞춘다.
  - 12/25 Combat 답: PR #13(리뷰 대기)에서 한 발마다 모든 화면에서 `HBWeaponComponent::OnWeaponFired`를 부른다. Player ↔ Combat 직접 include 금지(안건 2)에 맞게 `BP_HBPlayerCharacter`에서 연결해 몽타주를 재생한다. `HBWeaponComponent`를 캐릭터에 추가하는 것도 Player가 한다 (#13 머지 뒤).
  - 12/25: 몽타주 2개와 슬롯 연결 완료 (`645a6ac`). 임시 키로 재생 확인. 사격은 슬롯 `FireAdditive`(그룹 `FireGroup`), 재장전은 `UpperBody`(그룹 `DefaultGroup`). 그룹이 같으면 서로 끊으므로 나눴다.
  - 남은 일 (#13 머지 뒤): `BP_HBPlayerCharacter`에 `HBWeaponComponent` 추가, `OnWeaponFired`에서 `AM_Player_Rifle_Fire` 재생.
  - 12/28: `BP_HBPlayerCharacter`에 `HBWeapon` 컴포넌트를 추가하고, 서버 `BeginPlay`에서 `BP_Weapon_AR`을 만들어 장착한다 (임시 시작 무기). 2인 PIE에서 양쪽 창 모두 사격 동작 확인. 순서는 `Player_3주차_무기_연결_에디터_작업.md`.
- [x] **F-3. 2주차 F-3 (사격·재장전 입력 전달).** 12/25 Player 쪽 코드 완료 (`2438c23`, `fca3218`). 실제 무기 확인은 #13 머지 뒤.
  - 12/25: PR #12(인터페이스, `State.Player.Reloading` 태그) 머지됨. 구현은 PR #13(리뷰 대기)이고 `Reload()`는 아직 빈 함수다.
  - 구현: 누를 때 `StartFire()`, 뗄 때와 취소될 때 `StopFire()`, R키는 `Reload()`만 부른다. `IsReloading()`은 재장전 태그를 읽고, 조준은 **태그가 켜질 때** 푼다 (탄창이 가득 차 재장전이 시작되지 않으면 조준 유지).
  - 재장전 몽타주는 Player가 태그를 보고 각 화면에서 재생한다 (`BP_HBPlayerCharacter`의 `ReloadMontage`).
  - 확인: `hb.Player.SetReloading`(호스트 창 전용)으로 조준이 풀리는 것 확인. 콘솔을 열면 우클릭이 풀리므로 `SetBind O "hb.Player.SetReloading 1"`처럼 키에 묶어서 쓴다.
  - 남은 확인 (Combat 연결 뒤): 실제 발사, **클라이언트가 조준 중 R키를 눌렀을 때 조준 해제**.
  - 12/28 확인 완료: 호스트·클라이언트 모두 연사(초당 약 10발)와 재장전(2.2초), 클라이언트가 조준 중 R키를 눌렀을 때 조준 해제.

### G. 무기 소켓

- [x] **G-1. 소켓 이름을 Combat과 맞춘다.** 안: `WeaponSocket_R` (`hand_r`에 붙임). 12/22 Combat 동의, 공통 이름으로 `WeaponSocket_R`을 쓴다.
- [x] **G-2. 소켓 추가.** 12/25 `SK_Mannequin`의 `hand_r`에 추가, 위치는 기본값 (PR #14 리뷰 대기). 스켈레톤(`SK_Mannequin`)은 공용 `Characters/Mannequins/` 폴더에 있다. 스켈레톤 대신 `SKM_Manny` 메시에 소켓을 다는 방법도 있다. 어느 쪽에 둘지 Core에 묻고 정한다. → 스켈레톤에 두고 PR #14에서 Core 리뷰를 받는다.
- [ ] **G-3. 위치 맞추기.** (12/25: 레포에 무기 메시가 없어 메시가 들어온 뒤에 한다.) `BP_Weapon_AR`을 소켓 미리보기(Add Preview Asset)로 붙여 조준 자세에서 총구가 화면 중앙을 향하는지 본다. 무기마다 손잡이 위치가 다르면 Combat에 무기별 오프셋을 요청한다.
- [ ] **G-4. 캐릭터가 소켓 이름을 알려 주는 함수.** Combat이 이름을 하드코딩하지 않게 `GetWeaponAttachSocketName()`을 둘지, 데이터 에셋에 둘지 Combat과 정한다. 인터페이스에 추가하려면 Core 허락이 필요하다.
  - 12/22 Combat 답: 지금은 공통 이름으로 충분하다. 캐릭터마다 소켓 이름이 달라질 수 있으면 캐릭터가 이름을 알려 주는 방식도 고려하자고 함. v0.1에서는 미룬다.

### H. 반동 (안건 6이 정해진 뒤)

- [x] **H-1. 안건 6 확정.** Combat이 한 발마다 반동량을 계산해 넘기고, Player가 시점에 더하고 회복한다는 안. `VerticalRecoil`의 단위(도?)도 같이 확인한다.
  - 12/22 Combat 답: 역할 분담 동의. `VerticalRecoil` 도/발, `HorizontalRecoilRange` ±도, `RecoilRecoverySpeed`는 `FInterpTo` InterpSpeed. `AddRecoil` 규격은 기존 구현과 겹치는지 확인 뒤 확정. → 12/25 `AddRecoil(Pitch, Yaw, RecoverySpeed)`로 확정. Pitch는 +가 위, Yaw는 +가 오른쪽.
- [x] **H-2. (12/25, PR #14 리뷰 대기) `IHBAimProvider::AddRecoil(float Pitch, float Yaw, float RecoverySpeed)`.** `Interfaces/` 파일이라 Core 허락을 받고 추가한다.
- [x] **H-3. 시점 적용과 회복.** 12/25 코드 작성, 빌드 확인 (PR #14). PIE에서 `hb.Player.AddRecoil`로 호스트·클라이언트 창, 마우스로 누를 때의 회복까지 확인. 남은 확인: 실제 연사 (Combat이 `AddRecoil`을 연결한 뒤). → 12/28 실제 연사에서 쏜 사람 화면만 반동이 적용되고 돌아오는 것 확인. 본인 클라이언트에서만 실행한다. 받은 반동을 `AddControllerPitchInput`/`AddControllerYawInput`으로 바로 더하지 말고 목표량으로 쌓아 두고 Tick에서 나눠 적용한 뒤, `RecoverySpeed`로 되돌린다. 플레이어가 마우스로 직접 누른 만큼은 회복량에서 뺀다.
- [x] **H-4. 카메라 Tick과 합친다.** 12/25 `Tick`에서 `UpdateCamera` 다음에 `UpdateRecoil`을 부른다 (PR #14). 2주차 C-2의 카메라 보간 Tick 안에서 같이 처리한다. 코드가 커지면 이때 `UHBPlayerCameraComponent`로 나눈다.

안건 6이 이번 주에 정해지지 않으면 H는 다음 주로 넘긴다.

### I. 멀티플레이 확인

PIE: Net Mode = Play As Listen Server, Number of Players = 2. 맵은 `L_Test_Player`, 무기 확인은 `L_Test_Combat`.

- [x] **I-1.** (12/25) 상대 화면에서 내 캐릭터가 평상시엔 이동 방향으로 뛰고, 조준 중엔 4방향(대각선은 블렌드)으로 걷는다. 발이 미끄러지지 않는다.
- [x] **I-2.** (12/25, E-3) 상대 화면에서 내가 위아래를 보면 상체가 따라간다 (에임 오프셋).
- [x] **I-3.** (12/25) 점프 시작, 공중, 착지가 양쪽 화면에서 자연스럽다.
- [x] **I-4.** (12/25, F-1) (F를 했다면) 허리 사격 때 몸이 카메라 방향으로 돌고, 상대 화면에서도 같다.
- [x] **I-5.** (12/25) (A-1을 했다면) `NetEmulation.PktLag 100`에서 조준 이동 속도 270, 위치 튐 없음.
- [ ] **I-6.** (G를 했다면) 무기가 손에 붙어 있고 조준 자세에서 총구가 화면 중앙 쪽을 향한다.

### J. 마무리

- [ ] **J-1.** 커밋. C++은 `[Feat]`, 에셋은 `[Asset]`, 프로젝트 설정은 `[Chore]`. 컴파일되지 않는 코드는 올리지 않는다.
- [ ] **J-2.** 헤더를 바꿨으면 Live Coding을 쓰지 않고 에디터를 닫고 빌드한다 (팀 규칙).
- [ ] **J-3.** Develop 최신 내용을 병합해 빌드한 뒤 PR을 올린다. 승인 1개.
- [ ] **J-4.** Notion 개발일지를 쓴다.
- [x] **J-5.** (12/28) 4주차 작업 목록을 쓴다 (질주·소생 동작, 안건 4·7).

## 4. 요일별 순서

| 요일 | 작업 |
|---|---|
| 월 12/21 | A-2 ~ A-4, B, C-0 ~ C-3, 안건 6·소켓 이름을 Combat에 질문 |
| 화 12/22 | D-1 ~ D-3, PR #5가 머지됐으면 A-1 |
| 수 12/23 | D-4 (E, G는 12/24로 미룸) |
| 목 12/24 | E-1 ~ E-3, G, I-1 ~ I-3 |
| 금 12/25 | F, H (안건 6이 정해졌으면), I-4 ~ I-6, 나온 문제 수정, J |

시간이 모자라면 H, G, F 순서로 뺀다. A-1, C, D, E는 빼지 않는다.

## 5. 바뀌는 파일

| 파일 | 내용 | 작업 |
|---|---|---|
| `Source/BossRush/Core/HBCharacterBase.h/.cpp` | 상태 태그 그릇 (Core 파일, Player가 대신 구현해 Core 리뷰) | A-5 |
| `Source/BossRush/Player/HBPlayerCharacter.h/.cpp` | 생성자 교체, `Server_SetAiming` 제거, 조준 상태 태그 전환, 사격 중 몸 방향, 반동 | A-1, A-5, F, H |
| `Source/BossRush/Player/HBPlayerMovementComponent.h/.cpp` | (필요하면) 사격 중 플래그 | F-1 |
| `Source/BossRush/Player/HBPlayerAnimInstance.h/.cpp` | 새 파일 | D-1, E |
| `Content/Player/Animations/` | 가져온 애니메이션, `ABP_HBPlayer`, 블렌드 스페이스, 에임 오프셋 | C, D, E, F-2 |
| `Content/Player/BP_HBPlayerCharacter` | Anim Class 교체 | D-2 |
| `Content/Player/Input/IA_Fire`, `IA_Reload`, `IMC_Default`, `Content/Data/Player/DA_PlayerInput` | 입력 에셋 | A-3 |

다른 파트 폴더(`Core/`, `Types/`, `Interfaces/`, `Combat/`, `Characters/Mannequins/`)와 `Config/`, `BossRush.Build.cs`는 고치지 않고 담당자에게 요청한다.

## 6. 완료 기준 (안)

- 2인 리슨 서버 PIE에서 양쪽 모두 평상시 이동, 조준 4방향(대각선 블렌드) 이동, 점프 애니메이션이 상대 화면에서도 맞게 보인다.
- 조준 중 위아래를 보면 상대 화면에서 상체가 따라간다.
- 조준 이동 속도 270이 이동 예측으로 적용된다 (PR #5가 머지됐을 때).
- 애니메이션 값은 `UHBPlayerAnimInstance` 한 곳에서 계산한다.
- PR이 Develop에 올라가 있다.

F, G, H는 다른 파트 답이 왔을 때만 완료 기준에 넣는다.

## 7. 이번 주에 하지 않는 것

| 항목 | 예정 주차 |
|---|---|
| 질주, 다운·기어가기·소생 자세, 상호작용 대상 찾기 | 4주 (안건 4, 7) |
| 재장전 애니메이션 | Combat 재장전 구현 뒤 (Combat과 일정 확인) |
| 관전 카메라 | 5주 전 (안건 8) |
| 보조무기 전환 자세 | 6주 |
| 외형을 Belica로 교체, 리타겟 | v0.1 뒤 결정 |
| 크로스헤어, 탄퍼짐 표시 | UI 담당 |
| 어깨 전환 | MVP 이후 |
