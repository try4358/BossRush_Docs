# Player 파트(Part 2) 2주차 작업 목록

작성일: 2026-12-14 (월) · 담당: Part 2 Player · 기간: 12/14 (월) ~ 12/18 (금)

> **12/20 정리:** 끝난 항목에 체크했다. 하지 못한 일과 막힌 이유는 `Player_2주차_남은_작업.md`에 모았다.

이번 주 목표는 Notion 개발 일정의 **"[Player] 숄더뷰 카메라·조준" (2주, v0.1)** 이다. 같은 주에 파트 간 **규격 확정(◆)** 이 있다.

기준:

- Notion "팀 프로젝트 공유문" (2026-12-14 수정본): System Spec 2.1·4.1·4.3, 코어 시스템 규칙 5, 데이터 에셋 명세 2.1
- `BossRush` 레포 `Develop` `7ce2b94`, `feature/Player/character` `3501473` (PR #2)
- `Player_2주차_규격_안건.md` (이하 "안건 N")

**확인하지 못한 것**: Notion 일정의 2주차 Player 항목은 본문이 비어 있고, "파트별 주간 개발 목표" 문서는 읽지 못했다. 6절의 완료 기준은 내가 잡은 안이다.

## 1. 시작할 때 상태

| 항목 | 상태 | 이번 주 영향 |
|---|---|---|
| PR #2 (1주차 결과) | 열림, 충돌 없음, `HANSS-ExDB`에게 리뷰 요청함 | 머지돼야 Develop에서 분기할 수 있다 (B-1) |
| 안건 1 ~ 8 | 전부 미정. 12/14 Notion 수정본에도 결정된 것이 없다 | A에서 정한다 |
| `AHBCharacterBase` 생성자 | 기본 생성자뿐 | 이동 컴포넌트를 바꿀 수 없다. 조준 속도 예측(E)이 막혀 있다 |
| `UWeaponComponent` | 어느 브랜치에도 없다. `Weapon-Trace-Fire` 브랜치에는 아직 새 커밋이 없다 | 사격 입력 전달(F)이 막혀 있다 |
| `BP_HBGameMode` | Develop에도 Core 브랜치에도 없다 | 계속 `BP_HBGameMode_PlayerTest`로 테스트한다 |
| `WeaponTrace` 채널 | `DefaultEngine.ini`에 등록됨 (`ECC_GameTraceChannel2`). 명세에 적힌 이름 `ECC_WeaponTrace`는 코드에 없다 | 조준점 트레이스(D-5)에 필요. Core에 요청한다 |
| `RemoteViewPitch` | 엔진 `APawn`이 이미 복제한다 | 따로 만들지 않는다 |
| `DA_Player_Default` | 조준 값(ADS)까지 모두 들어 있다 | 필드를 추가할 필요가 없다 |

## 2. 막힌 것과 막히지 않은 것

| 작업 | 결정을 기다려야 하나 |
|---|---|
| C. 카메라 | 아니다. 바로 시작한다 |
| D. 조준 상태·조준점 | 거의 아니다. 안건 1의 제안(캐릭터가 `bIsAiming`을 가짐)대로 만들고, 다르게 정해지면 옮긴다 |
| E. 조준 이동 속도 | **그렇다.** 안건 3 (Core가 생성자 변경) |
| F. 사격 입력 전달 | **그렇다.** 안건 2 (Core·Combat과 인터페이스 합의) |
| G. 체력 0 연결 | **그렇다.** 안건 4 (Core) |

E, F, G가 이번 주 안에 풀리지 않아도 C, D만으로 이번 주 목표는 끝낼 수 있다.

## 3. 작업 목록

### A. 규격 확정

- [ ] **A-1. 안건 1 ~ 3을 먼저 정한다.** Core, Combat과 이야기하고 안건 문서의 "결정" 칸을 채운다.
- [ ] **A-2. 안건 4, 5를 정한다.** Core가 이번 주에 다운·소생을, Loot이 능력치 컴포넌트를 만든다.
- [ ] **A-3. 안건 6 ~ 8은 방향만 정한다.**
- [x] **A-4. Core에 요청한다**: `AHBCharacterBase` 생성자 변경(안건 3), `ECC_WeaponTrace` 이름 정의, `Interfaces/` 파일 추가 담당(안건 2).
- [ ] **A-5. 결정된 내용을 System Spec 4.1, 4.4, 5에 반영해 달라고 요청한다.**

### B. 브랜치

- [x] **B-1. PR #2 리뷰에 대응하고 머지한다.**
- [x] **B-2.** `git fetch origin` 뒤 `git switch -c feature/Player/camera-aim origin/Develop`
  - PR #2가 아직 머지되지 않았으면 `feature/Player/character`에서 분기한다. 머지된 뒤 Develop을 병합한다.
- [x] **B-3.** 첫 push는 `git push -u origin feature/Player/camera-aim`.

### C. 숄더뷰 카메라

- [x] **C-1. 조준 전환 보간.** 스프링암 길이, 소켓 오프셋, FOV를 `bIsAiming`에 따라 Hip 값과 ADS 값 사이에서 `FInterpTo` / `VInterpTo`로 옮긴다. 속도는 `CameraInterpSpeed`다.

  | 값 | 평상시 | 조준 |
  |---|---|---|
  | 스프링암 길이 | 300 | 120 |
  | 소켓 오프셋 | (0, 60, 20) | (0, 45, 15) |
  | FOV | 90 | 65 |

- [x] **C-2. 본인 화면에서만 Tick을 켠다.** 지금은 `bCanEverTick = false`다. `true`로 바꾸되 `bStartWithTickEnabled = false`로 두고, `PawnClientRestart()`에서 켠다. 다른 사람의 캐릭터는 카메라를 계산할 필요가 없다.
- [x] **C-3. 벽 충돌 확인.** 스프링암의 충돌 검사는 기본으로 켜져 있다 (`Camera` 채널, 반지름 12cm). 벽, 모서리, 낮은 천장에서 카메라가 벽을 뚫거나 떨리지 않는지 본다.
- [x] **C-4. 동료가 카메라를 밀지 않게 한다.** 엔진의 `Pawn`, `CharacterMesh` 프로필은 `Camera` 채널을 막는다. 그대로 두면 동료가 뒤로 지나갈 때 카메라가 앞으로 튄다. 플레이어의 캡슐과 메시가 `Camera` 채널을 무시하게 한다. 적(`EnemyCapsule`, `EnemyMesh`)은 이미 무시하게 설정돼 있다.

카메라 코드는 우선 `AHBPlayerCharacter`에 둔다. 1주차에 예정했던 `UHBPlayerCameraComponent`는 반동(3주차)까지 들어와 코드가 커지면 그때 나눈다.

### D. 조준

- [x] **D-1. 입력 에셋.** `Content/Player/Input/IA_Aim` (Digital bool)을 만들고 `IMC_Default`에 마우스 오른쪽 버튼(게임패드는 Left Trigger, 선택)을 추가한다. `DA_PlayerInput`의 `AimAction`에 연결한다.
- [x] **D-2. 입력 바인딩.** `Started`에서 조준 시작, `Completed`와 `Canceled`에서 조준 해제. 누르고 있는 동안만 조준한다 (명세: "우클릭 상태").
- [x] **D-3. `bIsAiming` 복제.**
  - 본인 화면은 서버 응답을 기다리지 않고 바로 바꾼다.
  - 서버에는 `Server_SetAiming(bool)` RPC로 알리고, 다른 클라이언트에는 복제한다 (`ReplicatedUsing = OnRep_IsAiming`, 조건 `COND_SkipOwner`).
  - 서버에서 값을 바꾼 뒤에는 OnRep을 직접 호출한다. 호스트 화면은 복제를 받지 않기 때문이다 (팀 규칙).
  - 값이 바뀌면 `FOnAimStateChanged`를 방송한다 (UI용, 안건 1).
- [x] **D-4. 조준 중 몸 방향.** 조준 중에는 `bOrientRotationToMovement = false`, `bUseControllerDesiredRotation = true`로 바꿔 캐릭터가 카메라 쪽을 보게 한다. 해제하면 되돌린다. 서버와 본인 클라이언트에서 똑같이 적용해야 위치 보정이 생기지 않는다.
  - 옆이나 뒤로 걸을 때 발이 미끄러져 보이는 것은 정상이다. 8방향 애니메이션은 3주차에 한다.
- [x] **D-5. 조준점 `GetAimPoint()`.** 카메라에서 화면 중앙으로 `CrosshairTraceDistance`(10000)만큼 `WeaponTrace` 채널로 트레이스한다. 맞으면 맞은 위치, 아니면 끝점을 돌려준다.
  - 자기 자신은 무시한다.
  - **카메라와 캐릭터 사이의 물체는 맞지 않게 한다.** 3인칭이라 카메라가 캐릭터 뒤에 있어서, 그대로 쏘면 캐릭터 뒤의 물체가 조준점이 될 수 있다. 트레이스 시작점을 캐릭터 앞까지 당긴다.
  - 총구에서 조준점까지의 2차 트레이스는 Combat 몫이다.
- [x] **D-6. 조준점 확인용 표시.** `DrawDebugSphere`로 조준점을 그려 확인한다. 커밋 전에 지우거나 콘솔 변수로 끈다. 실제 크로스헤어 위젯은 UI 담당이다.

### E. 조준 이동 속도 (안건 3이 풀린 뒤)

조준 중 속도는 `WalkSpeed × ADSSpeedMultiplier` = 450 × 0.6 = **270 cm/s**다.

- [x] **E-1. `UHBPlayerMovementComponent`** (`UCharacterMovementComponent` 상속)를 만들고 `GetMaxSpeed()`에서 조준 배율을 곱한다.
- [x] **E-2. 조준 상태를 이동 예측에 싣는다.** `FSavedMove_Character`의 `FLAG_Custom_0`에 조준 여부를 넣고, 서버는 `UpdateFromCompressedFlags()`에서 읽는다. 4주차 질주도 같은 방법으로 `FLAG_Custom_1`을 쓴다.
- [ ] **E-3. 조준 상태를 보내는 길을 하나로 합친다.** 이동 플래그로 서버가 조준 여부를 알게 되면 `Server_SetAiming`은 지운다. 두 경로로 보내면 값이 어긋날 수 있다.
- [ ] **E-4. 생성자 교체.** `AHBPlayerCharacter`가 `FObjectInitializer`로 이동 컴포넌트를 바꾼다. 교체한 뒤 `BP_HBPlayerCharacter`를 열어 이동 컴포넌트 값과 메시 설정이 그대로인지 확인한다.

**수요일까지 생성자가 바뀌지 않으면** E는 다음 주로 넘긴다. `MaxWalkSpeed`만 바꾸는 임시 코드는 넣지 않는다. 지연이 있을 때 조준을 시작하고 끝내는 순간 위치가 튈 수 있고, 나중에 다시 지워야 한다.

### F. 사격 입력 전달 (안건 2가 풀린 뒤)

- [x] **F-1.** `IA_Fire`, `IA_Reload`를 만들어 `IMC_Default`(마우스 왼쪽, R)와 `DA_PlayerInput`에 연결한다.
- [x] **F-2.** 합의한 인터페이스(초안: `IHBAimProvider`)를 캐릭터에 구현한다. D-5의 `GetAimPoint()`를 그대로 쓴다.
- [ ] **F-3.** 사격·재장전 입력을 무기 쪽 인터페이스(초안: `IHBWeaponHandler`)로 넘긴다. 무기가 없으면 아무 일도 하지 않는다.

인터페이스가 정해지지 않아도 `GetAimPoint()`는 먼저 만들어 둔다. Combat의 트레이스 사격이 이번 주라 조준점이 바로 필요하다.

### G. 체력 0 연결 (안건 4가 풀린 뒤)

- [ ] **G-1.** 서버 `BeginPlay`에서 `HealthComponent->OnHealthDepleted`를 받아 `AHBGameMode::HandlePlayerHealthDepleted(GetController())`를 부른다. 받는 함수는 `UFUNCTION()`이어야 한다.
- [ ] **G-2.** Core의 `ApplyDamage`와 다운 처리가 Develop에 올라온 뒤 실제로 불리는지 확인한다. 지금은 둘 다 TODO다.

다운 자세와 입력 차단은 4주차 일이다.

### H. 멀티플레이 확인

PIE: Net Mode = Play As Listen Server, Number of Players = 2. 맵은 `L_Test_Player`. 벽, 모서리, 낮은 천장을 추가해 둔다.

- [x] **H-1.** 호스트와 클라이언트 각자의 화면에서 우클릭으로 줌인·줌아웃이 부드럽게 된다.
- [x] **H-2.** 한쪽이 조준하면 상대 화면에서도 `bIsAiming`이 바뀌고 몸이 조준 방향을 본다. 호스트 → 클라이언트, 클라이언트 → 호스트 둘 다 본다.
- [x] **H-3.** 상대가 조준해도 내 카메라는 바뀌지 않는다.
- [x] **H-4.** 벽에 붙거나 동료가 뒤로 지나가도 카메라가 튀지 않는다.
- [x] **H-5.** 조준점 표시가 화면 중앙과 맞고, 캐릭터 뒤의 물체에 맞지 않는다.
- [ ] **H-6.** (E를 했다면) 네트워크 지연을 넣고 조준하며 걷는다. 콘솔에서 `NetEmulation.PktLag 100`. 조준을 시작하고 끝낼 때 위치가 튀지 않고, 속도가 270이다.

### I. 마무리

- [x] **I-1.** 커밋. C++은 `[Feat]`, 에셋은 `[Asset]`, 프로젝트 설정은 `[Chore]`를 쓴다 (1주차에 쓴 `[Config]`는 팀 규칙 목록에 없다). 컴파일되지 않는 코드는 올리지 않는다.
- [ ] **I-2.** 헤더를 바꿨으면 Live Coding을 쓰지 않고, 에디터를 닫고 빌드한다 (팀 규칙).
- [ ] **I-3.** Develop 최신 내용을 병합해 빌드한 뒤 PR을 올린다. 승인 1개.
- [ ] **I-4.** Notion 개발일지를 쓴다.
- [x] **I-5.** 3주차 작업 목록을 쓴다 (사격 자세·애니메이션, 안건 6 반동).

## 4. 요일별 순서

| 요일 | 작업 |
|---|---|
| 월 12/14 | PR #2 올림, 작업 목록 작성 |
| 화 12/15 | A-1, A-4, B, C-1, C-2 |
| 수 12/16 | C-3, C-4, D-1 ~ D-3, A-2 · A-3. **E를 이번 주에 할지 결정** |
| 목 12/17 | D-4 ~ D-6, H-1 ~ H-5, 풀린 것이 있으면 E → F → G 순서로 |
| 금 12/18 | H-6, 나온 문제 수정, I |

시간이 모자라면 G, F, E 순서로 뺀다. C와 D는 빼지 않는다.

## 5. 바뀌는 파일

| 파일 | 내용 | 작업 |
|---|---|---|
| `Source/BossRush/Player/HBPlayerCharacter.h/.cpp` | 카메라 보간, 조준 상태, 조준점, 입력 | C, D, F, G |
| `Source/BossRush/Player/HBPlayerMovementComponent.h/.cpp` | 새 파일. 조준 속도 예측 | E |
| `Content/Player/Input/IA_Aim` (`IA_Fire`, `IA_Reload`) | 새 에셋 | D-1, F-1 |
| `Content/Player/Input/IMC_Default`, `Content/Data/Player/DA_PlayerInput` | 매핑과 참조 추가 | D-1, F-1 |
| `Content/Maps/Test/L_Test_Player` | 카메라 확인용 벽, 천장 | H |

다른 파트 폴더(`Core/`, `Types/`, `Interfaces/`, `Combat/`)와 `Config/`는 고치지 않고 담당자에게 요청한다.

## 6. 완료 기준 (안)

- 2인 리슨 서버 PIE에서 양쪽 모두 우클릭 조준 줌이 되고, 상대의 조준 상태와 몸 방향이 보인다.
- 카메라 값이 코드가 아니라 `DA_Player_Default`에서 나온다.
- 벽과 동료 때문에 카메라가 튀지 않는다.
- `GetAimPoint()`가 화면 중앙의 조준 지점을 돌려주고, Combat이 쓸 수 있다.
- 안건 1 ~ 5의 "결정" 칸이 채워져 있다.
- PR이 Develop에 올라가 있다.

E, F, G는 안건이 풀렸을 때만 완료 기준에 넣는다.

## 7. 이번 주에 하지 않는 것

| 항목 | 예정 주차 |
|---|---|
| `UHBPlayerAnimInstance`, 8방향 스트레이프, 에임 오프셋, 견착 자세 | 3주 |
| 반동을 시점에 적용 | 3주 (안건 6) |
| 질주, 다운·소생 자세, 상호작용 대상 찾기 | 4주 (안건 7) |
| 관전 카메라 | 5주 전 (안건 8) |
| 크로스헤어 위젯, 탄퍼짐 표시 | UI 담당 |
| 어깨 전환 | MVP 이후 |
