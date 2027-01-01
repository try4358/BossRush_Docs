# Player 파트(Part 2) 4주차 작업 목록

작성일: 2026-12-28 (월) · 담당: Part 2 Player · 기간: 12/28 (월) ~ 1/1 (금)

이번 주 목표는 개발 일정의 **"질주·소생 동작" (4주, v0.1)** 이다. 다음 주(1/4)가 v0.1 판정이라, 새 기능은 이번 주에 끝내고 5주차는 통합과 버그 수정만 한다.

기준:

- `BossRush` Develop `8a6ee84`, PR #20 (무기 연결, 열림)
- Notion 코어 시스템 규칙 1.1 (다운·소생·사망), System Spec 1.2, 3, 4.3
- `2주차/Player_2주차_규격_안건.md` (이하 "안건 N"), `3주차/Player_3주차_작업_목록.md`

**확인하지 못한 것**: Notion 일정의 4주차 Player 항목은 본문이 비어 있고, "파트별 주간 개발 목표" 문서는 열리지 않았다. 6절의 완료 기준은 내가 잡은 안이다. 1/1 (금)은 신정이지만 작업하기로 했다 (12/28 결정, 실제 작업일 5일).

## 1. 시작할 때 상태

| 항목 | 상태 | 이번 주 영향 |
|---|---|---|
| 다운·소생 판정 | Core가 Develop에 구현했다. 체력 0 연결, 출혈 30초, 소생 4초, 거리·피격 취소, 사망 시 폰 제거와 관전 전환 | 판정은 만들지 않는다. 캐릭터의 반응만 만든다 |
| 상태 태그 | 서버가 `State.Player.Downed`, `State.Player.Reviving`을 켜고 끈다. 모든 화면에 복제된다 | `OnStateTagChanged`에서 받는다 |
| 다운 중 사격·재장전 | Combat이 서버에서 막는다 (`IsOwnerDowned`) | Player는 입력과 자세만 막는다 |
| 소생 중 사격·재장전 | 막는 코드가 없다 | Player가 입력에서 막는다 (B-3) |
| 상호작용 | `RequestInteract`, `RequestStopInteract`, `IHBInteractable`이 있다. 소생 대상은 `AHBCharacterBase`가 구현했다. `IA_Interact`는 없다 | 대상 찾기와 입력을 만든다 (C) |
| 상호작용 거리 | `MaxInteractDistance`(300)는 GameMode만 들고 있어 클라이언트가 읽지 못한다 | C-2 |
| 질주 | `SprintSpeed`(650), `State.Player.Sprinting`, `FLAG_Custom_1` 자리, `SprintAction` 칸만 있다 | 기능 전체를 만든다 (D) |
| 애니메이션 | Lyra에 질주, 기어가기, 소생 동작이 없다 (12/28 확인). 웅크리기는 있다 | 질주는 Jog로, 소생은 웅크리기로 대신한다 (E) |
| 테스트용 GameMode | `BP_HBGameMode_PlayerTest`에 `GameRules`, `RushData`가 비어 있다 | 지금은 `L_Test_Player`에서 다운되지 않는다 (A-2) |

## 2. 정한 것과 남은 결정

| 항목 | 내용 |
|---|---|
| 질주 범위 | **기능 전체를 만든다.** System Spec의 v0.1 범위에 질주가 있고, 다른 주차에 질주 항목이 없다 |
| 안건 4 | 체력 0 연결은 Core가 구현해 끝났다. 다운 중 속도·입력·자세는 Player가 한다 (Core PR 리뷰 때 확인받는다) |
| 안건 7 | 홀드 중단(`RequestStopInteract`)과 소생 대상은 Core가 구현해 끝났다. 대상 찾기는 Player가 한다. 거리 값 읽는 방법만 남았다 (C-2) |
| 안건 8 (관전 카메라) | 5주차 v0.1 판정 전까지 정한다. 이번 주에는 만들지 않는다 |
| 질주 입력 방식 | **결정 (12/28):** 누르고 있는 동안 질주. 나중에 설정에서 켜고 끄기(토글) 방식도 고를 수 있게, 입력 처리와 질주 상태를 나눠 둔다 (D-1) |
| 질주 중 사격 | **결정 (12/28):** 조준·사격·재장전을 시작하면 질주를 멈춘다 |
| 상호작용 키 | **결정 (12/28):** 기본은 E키이고 나중에 바뀔 수 있다. 코드와 안내 문구에 키 이름을 직접 쓰지 않는다 (C-1, C-4) |
| 다운 중 카메라 | **안:** 시점 회전은 그대로 되고, 높이 조정은 자세를 넣은 뒤 보고 정한다 |

"안"은 명세에 없어 임시로 정한 것이다. 바꾸려면 B를 시작하기 전에 정한다.

## 3. 작업 목록

### A. 준비

- [x] **A-1. PR #20 머지.** 12/28 완료. 머지한 뒤 `git fetch origin`, `git switch --no-track -c feature/Player/downed-revive origin/Develop`. 첫 push는 `git push -u origin feature/Player/downed-revive`.
  - `SK_Mannequin`, `DefaultEditor.ini`의 로컬 변경은 필요 없는 것이면 되돌린다.
- [x] **A-2. 다운을 테스트할 수 있게 한다.** 12/28 완료. `BP_HBGameMode_PlayerTest`에 `GameRules = DA_GameRules_Dev`, `RushData = DA_Rush`를 지정한다. `L_Test_Player`에 `BP_TestDamageVolume`을 놓는다.
  - 다운은 **Boss 단계에서만** 된다. Play한 뒤 호스트 콘솔 `HBStartReady` → 모든 창에서 `HBReady 1` → 카운트다운이 끝나면 Boss 단계다.
  - 혼자 다운되면 전멸로 처리되므로 2인 이상으로 한다.
- [ ] **A-3. 안건 정리 (3주차 A-2).** 안건 4, 7의 "결정" 칸을 위 표대로 채운다. 안건 5(능력치 반영)는 Loot에 묻고, 안건 8은 Core와 정한다. → 12/28: 안건 4, 7의 결정 칸을 채웠다. 안건 5, 8은 질문을 써 두었고 답을 기다린다 (`Player_4주차_디스코드_요청.md`).

### B. 다운·소생 중 캐릭터 반응 (C++)

- [x] **B-1. 태그 받기.** 12/28 완료. `OnStateTagChanged`에 `Downed`, `Reviving`을 추가한다. 재장전처럼 본인 화면도 서버 값을 따른다.
- [x] **B-2. 다운 진입 처리.** 12/28 완료. 조준 해제, 사격 중지(`StopFire`)와 사격 자세 종료, 질주 해제, 점프 중지, 남은 반동 제거.
- [x] **B-3. 입력 차단.** 12/28 완료. 행동별 조건을 `CanAim()`처럼 함수로 모은다.

  | 행동 | 다운 | 소생하는 중 |
  |---|---|---|
  | 이동 | 기어가기 120 | 차단 |
  | 시점 회전 | 가능 | 가능 |
  | 점프, 질주, 조준 | 차단 | 차단 |
  | 사격, 재장전 | 차단 | 차단 |
  | 상호작용 | 차단 | 키를 떼면 중단 |

  - 서버도 확인한다. 이동 플래그로 들어온 조준·질주·사격 자세는 다운·소생 중이면 `UpdateFromCompressedFlags`에서 끈다. 그러지 않으면 늦게 온 입력이 태그를 다시 켤 수 있다.
  - 소생 중 사격은 입력에서만 막는다. 서버에서도 막으려면 Combat에 `Reviving` 확인을 요청한다.
  - 소생을 시작할 때 이미 재장전 중이면 재장전은 계속되게 둔다.
- [x] **B-4. 기어가기 속도.** 12/28 완료. `UHBPlayerMovementComponent::GetMaxSpeed()`에서 다운이면 `DownedCrawlSpeed`를 돌려준다. 조준·질주 배율보다 먼저 본다.
  - 다운은 서버가 정하므로 시작하는 순간 클라이언트가 지연만큼 늦게 느려진다. 그때 한 번 생기는 위치 보정은 허용하고, 계속 튀지 않는지만 본다.
- [x] **B-5. 소생된 뒤 복구.** 12/28 완료. 이동 속도, 입력, 몸 방향이 원래대로 돌아온다. 키를 누른 채 소생돼도 조준·질주가 저절로 켜지지 않는다.

### C. 상호작용 (소생)

- [x] **C-1. 입력.** 12/29 완료 (PIE에서 호스트·클라이언트 확인). `IA_Interact` (Digital bool)를 만들고 `IMC_Default`의 E키, `DA_PlayerInput`의 `InteractAction`에 연결한다. Started에서 `RequestInteract(대상)`, Completed·Canceled에서 `RequestStopInteract()`.
  - 키는 `IMC_Default`에서만 정한다. C++은 `InteractAction`만 바인딩하고 `EKeys::E`를 쓰지 않는다. 그러면 키를 바꿀 때 `IMC_Default`만 고치면 된다.
  - 플레이어가 설정 화면에서 키를 바꾸는 기능은 이번 주에 만들지 않는다. 필요해지면 Enhanced Input의 사용자 키 설정(Player Mappable Key)을 쓴다.
- [x] **C-2. 거리 값.** 12/29 완료 (추천안대로 `AHBGameState::GetGameRules()` 추가, 클라이언트에서 300 확인. Core 리뷰는 PR에서 받는다). 클라이언트가 `MaxInteractDistance`를 읽을 방법을 정한다.
  - **추천:** `AHBGameState`가 게임 규칙 에셋을 복제로 참조한다 (Core 파일이라 PR 리뷰). 서버와 같은 값을 쓰게 된다.
  - PR이 늦으면 임시로 Player 쪽에 300을 두고, 서버가 다시 확인하게 한다.
- [x] **C-3. 대상 찾기.** 12/29 완료 (자동 실행과 PIE로 확인). 본인 화면에서만 0.1초마다 거리 안의 액터를 모으고, `IHBInteractable::CanInteract()`로 거른 뒤, 화면 중앙에 가장 가까운 것을 고른다. 벽 너머는 제외한다. 보상 상자(Loot, 이번 주)도 같은 인터페이스라 소생 전용으로 만들지 않는다.
  - 클라이언트는 `LifeState`를 최대 약 1초 늦게 받는다 (`PlayerState` 기본 복제가 초당 1회). 다운 직후 대상으로 안 잡힐 수 있다. → 12/29: `SetLifeState()`에 `ForceNetUpdate()`를 직접 넣었다. Core 리뷰는 PR에서 받는다.
- [x] **C-4. UI에 알리기.** 12/29 완료 (자동 실행과 PIE로 확인, UI 전달은 남음). 대상이 바뀔 때 `OnInteractTargetChanged`를 방송한다. UI는 `GetInteractionText()`로 안내 문구를 띄운다.
  - 안내에 키를 함께 보여 줄 때는 "E"라고 직접 쓰지 않고, `InteractAction`에 지금 연결된 키를 Enhanced Input에서 읽어 표시한다 (`QueryKeysMappedToAction`). UI에 전달한다. → `GetInteractKey()`로 만들었다. 조종을 시작한 직후 한두 프레임은 빈 키가 나오므로, UI는 문구를 띄울 때마다 읽는다.
  - **소생 진행률은 지금 만들 수 없다.** 소생이 끝나는 시간이 서버 타이머에만 있고 복제되지 않는다. Core·UI와 필요한지 먼저 정한다.
- [x] **C-5. 임시 명령 정리.** 12/29 완료 (삭제 후 빌드, 자동 실행으로 소생·상자 확인). 연결이 끝나면 Core의 `HBInteract`, `HBStopInteract`를 지운다. 주석에 "Player 파트가 연결하면 지운다"고 적혀 있다. Core 파일이라 C-2 PR에 같이 넣는다.

### D. 질주

브랜치: B, C가 머지된 뒤 `feature/Player/sprint`.

- [x] **D-1. 입력.** `IA_Sprint` (Digital bool)를 만들고 `IMC_Default`의 왼쪽 Shift, `DA_PlayerInput`의 `SprintAction`에 연결한다. Started에서 질주를 요청하고, Completed·Canceled에서 요청을 푼다. → 12/31 완료 (PR #33). 조준·사격·재장전 중에 누른 키는 무시하고, 끝난 뒤 다시 눌러야 한다.
  - **토글 방식을 나중에 넣을 수 있게** "질주하고 싶다"는 값(`bSprintRequested`)을 따로 둔다. 키 입력은 이 값만 바꾸고, 실제 질주 여부는 이 값과 `CanSprint()`로 정한다. 토글을 넣을 때는 입력 함수 두 개만 고치면 된다. 설정 값과 화면은 이번 주에 만들지 않는다.
- [x] **D-2. 이동 예측.** 조준(`FLAG_Custom_0`)과 같은 구조로 `FLAG_Custom_1`에 싣는다. 고칠 곳은 `UpdateFromCompressedFlags`, `ClientUpdatePositionAfterServerUpdate`, `Clear`, `SetMoveFor`, `CanCombineWith`, `GetCompressedFlags` 여섯 군데다. 하나라도 빠지면 지연이 있을 때 위치가 튄다. → 12/31 완료 (PR #33). 조준이나 사격 자세와 함께 온 질주는 서버가 끈다.
- [x] **D-3. 속도와 조건.** `GetMaxSpeed()`에서 질주면 `SprintSpeed`(650). 조건은 `CanSprint()` 한 곳에 모은다. → 12/31 완료 (PR #33). 이동 입력과 땅 조건은 `UpdateSprint()`가 본다. 650을 직접 넣지 않고 `SprintSpeed ÷ WalkSpeed` 배율을 곱해, 기본 속도가 바뀌면 질주도 함께 바뀐다. 질주 중 점프하면 공중에서도 질주 속도를 유지한다. 사격 키를 뗀 뒤 유지 시간(0.5초)에 질주하면 사격 자세를 바로 끝낸다.
  - 이동 입력이 있을 때만, 땅에서 시작, 다운·소생 중이 아닐 때
  - 조준·사격·재장전을 시작하면 질주를 멈추고 `bSprintRequested`도 끈다. 다시 질주하려면 키를 다시 눌러야 한다 (재장전 뒤 조준과 같은 규칙)
  - 재장전 중에는 질주할 수 없다. 재장전은 키를 누를 때가 아니라 재장전 태그가 켜질 때 질주를 멈춘다. 탄창이 가득 찼을 때 R키를 눌러도 질주가 끊기지 않는다
  - 평상시에는 몸이 이동 방향을 보므로 옆·뒤 질주를 따로 막지 않는다
- [x] **D-4. 상태 태그.** 서버가 `State.Player.Sprinting`을 켜고, `IsSprinting()`은 `IsAiming()`처럼 본인 화면에서는 본인 입력을 돌려준다. → 12/31 완료 (PR #33).

### E. 애니메이션

- [x] **E-1. AnimInstance 값.** `UHBPlayerAnimInstance`에 `bIsDowned`, `bIsReviving` (System Spec 3), `bIsSprinting`을 추가한다. → 12/30: `bIsDowned`, `bIsReviving` 완료 (PR #30). 12/31: `bIsSprinting` 완료 (PR #33).
- [x] **E-2. 질주.** Lyra에 질주 동작이 없어 `MM_Rifle_Jog_Fwd`를 빠르게 재생한다. `BS_Player_Rifle_Jog`의 속도 축을 650까지 늘리고 650에 재생 속도 약 1.08로 넣는다 (지금 450에서 0.75). 어색하면 무료 질주 동작을 찾는다. → 12/31 완료 (PR #33). 450(0.75)은 그대로 두고 650(1.08) 샘플을 추가했다.
- [x] **E-3. 다운·기어가기.** `에셋_후보_목록.md`의 MC Sample Animation Pack(무료)에서 부상 이동, 기어가기 진입을 확인해 리타겟한다. 방법은 3주차 C-1과 같다. **맞는 동작이 있는지는 아직 확인하지 않았다.** 없으면 Lyra `MM_Rifle_Crouch_Idle`, `Crouch_Walk_Fwd`로 대신한다. → 12/30 완료 (PR #30). MC Sample의 `ProneCrawl` 동작을 썼다. 반복본 `am_ProneCrawl_Loop_Fwd_v2`는 원본을 잘라 이음새를 보정한 것이다. 재생 속도는 `GroundSpeed ÷ 70`으로, 조금 미끄러지지만 덜 급해 보이는 값이다 (미끄러지지 않는 값은 52.5).
- [x] **E-4. 소생하는 자세.** 무료 후보가 없다. Lyra `MM_Rifle_Crouch_Entry`, `Crouch_Idle`, `Crouch_Exit`로 대신한다. 유료 팩을 살지는 v0.1 뒤에 정한다. → 12/30 완료 (PR #30). 웅크리기 대신 MC Sample의 `StandDrillLow` 동작을 썼다. 소생하는 동안 손에 든 무기는 숨긴다.
- [x] **E-5. ABP_HBPlayer 연결.** 다운과 소생은 전신 자세다. 다운·소생 중에는 에임 오프셋을 끄고, 재장전·사격 몽타주가 남지 않는지 본다. → 12/30 완료 (PR #30). 최종 출력 앞에 전신 스테이트 머신 `FullBody`를 두었다. 엎드리기·일어나기 중에는 이동과 점프를 막는다. 코드가 상태 이름으로 찾으므로 `FullBody`, `Normal`, `Prone`, `ReviveExit`의 이름을 바꾸지 않는다.
- [ ] **E-6. 캡슐.** 다운 자세가 바닥에 붙으면 캡슐 크기는 그대로 둔다. 크기를 바꾸면 이동 예측과 소생 거리에 영향이 있어 v0.1에서는 건드리지 않는다.
- [x] **E-7. Hip 이동 사격 자세 (목록에 없던 수정).** 12/30 완료 (PR #31). 조준하지 않고 이동하며 쏘면 총을 내린 Jog 자세에 반동만 더해져, 쏘지 않는 것처럼 보였다. 사격 자세이고 조준 중이 아니면 상체(`spine_01` 위)를 `MM_Rifle_Idle_Hipfire`로 바꾼다. `UpperBody` 슬롯 앞에 넣어 재장전이 우선한다.

### F. 3주차에서 넘어온 것

- [x] **F-1. PR #20의 미검증 항목.** 1/1 확인. 사망할 때 폰이 제거되므로, 이때 무기도 같이 사라지는지 본다. `PktLag 100`에서 사격·재장전도 본다.
- [x] **F-2. 무기 위치 (3주차 G-3, I-6).** 1/1 확인 (AR, 총구 위치 정상). 무기 메시가 들어온 뒤에 한다. v0.1 화면에 총이 보여야 하므로, 메시는 PR #23에 올라왔다 (12/28, 머지 전).

### G. 멀티플레이 확인

PIE: Play As Listen Server, 2인. 호스트와 클라이언트가 각각 다운·소생하는 쪽을 해 본다.

- [x] **G-1.** 체력이 0이 되면 양쪽 화면에서 다운 자세가 보이고, 120으로 기어간다. 조준·사격·재장전·점프·질주가 되지 않는다. → 12/30 확인. 12/31: 다운 중 질주가 막히는 것도 확인.
- [x] **G-2.** 조준하거나 연사하는 도중 다운돼도 조준과 사격이 바로 풀린다. → 12/30 확인.
- [x] **G-3.** 상호작용 키(기본 E)를 4초 누르면 소생되고 체력이 30이다. 소생된 뒤 이동·조준·사격이 정상이다. → 12/30 확인.
- [x] **G-4.** 키를 떼거나 소생하는 쪽이 맞으면 취소되고, 소생하던 사람이 바로 움직일 수 있다. → 12/30 확인.
- [x] **G-5.** 질주 650, 놓으면 450. 조준·사격·재장전을 시작하면 질주가 풀리고, 키를 계속 누르고 있어도 저절로 다시 켜지지 않는다. 상대 화면에서도 발이 크게 미끄러지지 않는다. → 12/31 확인 (1/1: 샷건 PR #32를 병합한 뒤에도 확인).
- [x] **G-6.** `NetEmulation.PktLag 100`에서 질주를 반복해도 위치가 튀지 않는다 (`p.NetShowCorrections 1`). → 12/31 확인.
- [x] **G-7.** 30초 동안 소생하지 않으면 사망하고, 그 캐릭터의 무기가 남지 않는다. → 1/1 확인. 살아 있는 사람이 없으면 바로 전멸(Result)로 끝나고 출혈 타이머도 지워진다. 그래서 마지막에 다운된 사람은 30초가 지나도 사망으로 바뀌지 않는다 (Core `CheckRushWipe()`의 의도된 동작).

### H. 마무리

- [x] **H-1.** 헤더를 바꿨으면 Live Coding을 쓰지 않고 에디터를 닫고 빌드한다 (팀 규칙). → 1/1: Develop(PR #32 포함) 병합 뒤 빌드 성공.
- [x] **H-2.** 커밋. C++은 `[Feat]`, 에셋은 `[Asset]`.
- [x] **H-3.** Develop을 병합해 빌드한 뒤 PR. Player 폴더만 고쳤으면 직접 머지하고, `Core/`를 고쳤으면 Core 확인 뒤 머지한다. → 1/1: PR #33 머지 (`7d691c7`).
- [ ] **H-4.** Notion 개발일지 (3주차 것 포함).
- [x] **H-5.** 5주차 작업 목록 (통합·버그 수정, 안건 8). → 1/1: 초안 `5주차/Player_5주차_작업_목록.md`.

## 4. 요일별 순서

| 요일 | 작업 |
|---|---|
| 월 12/28 | A-1 ~ A-3, B-1 ~ B-3. Core(거리 값, 진행률)와 Combat(무기 메시)에 확인 |
| 화 12/29 | B-4, B-5, C-1 ~ C-5 (완료, PR #29 머지) |
| 수 12/30 | E-3 에셋 확인 (12/29에서 넘어옴), E-1, E-3 ~ E-5, G-1 ~ G-4 (완료, PR #30 머지. E-1의 `bIsSprinting`만 D로 넘김), E-7 (PR #31 머지) |
| 목 12/31 | D, E-1의 `bIsSprinting`, E-2, G-5, G-6 (완료, PR #33은 1/1 머지) |
| 금 1/1 | G-7, F-1, 나온 문제 수정, 두 번째 PR, H |

다운·소생을 질주보다 먼저 한다. 다운·소생이 없으면 v0.1 한 판을 끝까지 돌릴 수 없지만, 질주는 없어도 돌아간다. 시간이 모자라면 E-3·E-4의 자세를 임시 동작으로 두고, D는 5주차로 넘긴다.

## 5. 바뀌는 파일

| 파일 | 내용 | 작업 |
|---|---|---|
| `Source/BossRush/Player/HBPlayerCharacter.h/.cpp` | 다운·소생 반응, 입력 차단, 상호작용, 질주 | B, C, D |
| `Source/BossRush/Player/HBPlayerMovementComponent.h/.cpp` | 기어가기 속도, 질주 플래그 | B-4, D-2, D-3 |
| `Source/BossRush/Player/HBPlayerAnimInstance.h/.cpp` | 새 상태 값 | E-1 |
| `Source/BossRush/Core/HBGameState.h/.cpp` | 게임 규칙 참조 (**Core 리뷰**) | C-2 |
| `Source/BossRush/Core/HBPlayerController.h/.cpp` | 임시 명령 삭제 (**Core 리뷰**) | C-5 |
| `Content/Player/Input/`, `Content/Data/Player/DA_PlayerInput` | `IA_Interact`, `IA_Sprint` | C-1, D-1 |
| `Content/Player/Animations/` | 다운·소생·질주 동작, `ABP_HBPlayer` | E |
| `Content/Player/BP_HBGameMode_PlayerTest`, `Content/Maps/Test/L_Test_Player` | 테스트 설정 | A-2 |

대상 찾기 코드가 커지면 `HBPlayerCharacter`에서 떼어 `Player/`의 별도 컴포넌트로 옮긴다.

## 6. 완료 기준 (안)

- 2인 리슨 서버에서 다운 → 기어가기 → 소생 → 다시 전투가 콘솔 명령 없이 상호작용 키(기본 E)로 이어진다 (Boss 단계로 넘기는 명령은 제외).
- 다운·소생 중 막아야 할 행동이 호스트와 클라이언트 모두에서 막힌다.
- 다운과 소생 자세가 상대 화면에서도 보인다. 임시 동작이어도 된다.
- 질주 650이 이동 예측으로 적용되고, 지연 100ms에서 위치가 튀지 않는다.
- PR이 Develop에 머지돼 있다.

## 7. 이번 주에 하지 않는 것

| 항목 | 예정 |
|---|---|
| 질주 토글 설정, 키 변경 화면 | 설정 화면을 만들 때 (주차 미정) |
| 관전 카메라 | 5주 전 결정 (안건 8) |
| 보조무기 전환 자세 | 6주 |
| 회복 키트 사용 | 8주 |
| 착지 동작, 대각선 출발 발 끌림 다듬기 | v0.1 뒤 |
| 스태미나 | 넣지 않는다 (코어 시스템 규칙의 범위 밖) |
