# Player 파트(Part 2) 1주차 에디터 작업

작성일: 2026-12-09 (수) · 담당: Part 2 Player · 대상 작업: `Player_1주차_작업_목록.md`의 D-1 ~ D-5

C++(C-1 ~ C-5)이 끝난 뒤 에디터에서 만들 에셋의 세부 순서다. 엔진은 UE 5.5다.

## 0. 시작 전 확인

- [ ] `HBPlayerStatsDataAsset`, `HBPlayerInputConfig`, `HBPlayerCharacter`가 빌드되어 에디터에서 보인다 (C-5).
- [ ] 브랜치가 `feature/Player/character`다.
- [ ] Core에 보낸 A-2(`BP_HBGameMode` 담당), A-3(입력 에셋 위치)의 답을 확인한다. 답이 없으면 이 문서대로 진행한다.
- [ ] `git lfs install`을 이 PC에서 한 번 실행했다. `.uasset`, `.umap`은 Git LFS로 관리된다.

## 만들 에셋 한눈에 보기

| 작업 | 에셋 | 위치 | 종류 |
|---|---|---|---|
| D-1 | `IA_Move`, `IA_Look`, `IA_Jump` | `Content/Player/Input/` | Input Action |
| D-1 | `IMC_Default` | `Content/Player/Input/` | Input Mapping Context |
| D-2 | `DA_Player_Default` | `Content/Data/Player/` | Data Asset (`HBPlayerStatsDataAsset`) |
| D-3 | `DA_PlayerInput` | `Content/Data/Player/` | Data Asset (`HBPlayerInputConfig`) |
| D-4 | `BP_HBPlayerCharacter` | `Content/Player/` | Blueprint (`HBPlayerCharacter`) |
| D-5 | `BP_HBGameMode_PlayerTest` | `Content/Player/` | Blueprint (`HBGameMode`) |
| D-5 | `L_Test_Player` | `Content/Maps/Test/` | Level |

순서대로 만든다. 뒤 에셋이 앞 에셋을 참조한다 (IA → IMC → DA_PlayerInput → BP 캐릭터 → GameMode → 맵).

## D-1. 입력 에셋

템플릿의 입력 에셋은 `Content/ThirdPerson/Input/`에 있다 (`Actions/IA_Move`, `Actions/IA_Look`, `Actions/IA_Jump`, `IMC_Default`). 이 폴더는 Player 폴더가 아니므로 옮기거나 고치지 않는다.

**새로 만드는 것을 권한다.** 템플릿 `IMC_Default`를 복제하면 복제본의 매핑이 여전히 템플릿의 `IA_*`를 가리킨다. 복제했다면 매핑마다 액션을 `Content/Player/Input/` 쪽으로 다시 골라야 한다. 에셋이 4개뿐이라 새로 만드는 편이 실수가 적다. 키 설정이 헷갈리면 템플릿 `IMC_Default`를 열어 비교한다.

### D-1-1. 폴더

콘텐츠 브라우저에서 `Content/Player/` 아래에 `Input` 폴더를 만든다.

### D-1-2. Input Action 3개

`Content/Player/Input/`에서 우클릭 → **Input → Input Action**.

| 에셋 | Value Type | 그 밖의 설정 |
|---|---|---|
| `IA_Move` | Axis2D (Vector2D) | 없음 |
| `IA_Look` | Axis2D (Vector2D) | 없음 |
| `IA_Jump` | Digital (bool) | 없음 |

트리거와 모디파이어는 IA에 달지 않고 IMC의 키마다 단다. `IA_Jump`에 Hold 같은 트리거를 달면 점프 동작이 바뀌므로 비워 둔다.

### D-1-3. Input Mapping Context

`Content/Player/Input/`에서 우클릭 → **Input → Input Mapping Context** → 이름 `IMC_Default`.

열어서 Mappings의 `+`로 액션을 추가하고, 액션마다 키를 추가한다.

**IA_Move**

| 키 | 모디파이어 | 결과 값 |
|---|---|---|
| W | Swizzle Input Axis Values (Order: YXZ) | (0, 1) |
| S | Swizzle Input Axis Values (YXZ), Negate | (0, -1) |
| A | Negate | (-1, 0) |
| D | 없음 | (1, 0) |
| Gamepad Left Thumbstick 2D-Axis | Dead Zone | 선택 |

키보드 키는 1차원 값(1.0)만 내므로 X에 들어간다. W·S는 Swizzle로 Y로 옮긴다. 코드는 `Axis.Y`를 앞뒤, `Axis.X`를 좌우로 쓴다 (`Input_Move`).

S에 모디파이어 두 개를 달 때 순서는 Swizzle → Negate다. Negate의 X·Y·Z 체크는 기본값(전부 체크)으로 둔다.

**IA_Look**

| 키 | 모디파이어 |
|---|---|
| Mouse XY 2D-Axis | Negate (X 체크 해제, Y만 체크) |
| Gamepad Right Thumbstick 2D-Axis | Dead Zone (선택) |

템플릿과 같은 설정이다. PIE에서 마우스를 위로 올렸을 때 아래를 보면 Negate의 Y 체크를 반대로 바꾼다. 코드는 고치지 않는다 (`Input_Look` 주석).

**IA_Jump**

| 키 | 트리거·모디파이어 |
|---|---|
| Space Bar | 없음 |
| Gamepad Face Button Bottom | 없음 (선택) |

저장한다 (Ctrl+S 또는 콘텐츠 브라우저의 Save All).

### D-1 확인

- [ ] `Content/Player/Input/`에 4개 에셋이 있다.
- [ ] `IMC_Default`의 매핑 3개가 모두 `Content/Player/Input/`의 IA를 가리킨다 (액션 이름에 마우스를 올리면 경로가 보인다).

## D-2. DA_Player_Default

1. `Content/Data/Player/`에서 우클릭 → **Miscellaneous → Data Asset**.
2. 클래스 선택 창에서 `HBPlayerStatsDataAsset`을 고른다.
3. 이름을 `DA_Player_Default`로 한다.
4. 열어서 값이 코드 기본값(데이터 명세 2.1)과 같은지 확인한다. 고치지 않는다.

| 분류 | 필드 | 값 | 1주차에 쓰나 |
|---|---|---|---|
| Stats | MaxHP | 100 | 쓴다 |
| Movement | WalkSpeed | 450 | 쓴다 |
| Movement | SprintSpeed | 650 | |
| Movement | ADSSpeedMultiplier | 0.6 | |
| Movement | DownedCrawlSpeed | 120 | |
| Camera | HipArmLength | 300 | 쓴다 |
| Camera | ADSArmLength | 120 | |
| Camera | HipSocketOffset | (0, 60, 20) | 쓴다 |
| Camera | ADSSocketOffset | (0, 45, 15) | |
| Camera | HipFOV | 90 | 쓴다 |
| Camera | ADSFOV | 65 | |
| Camera | CameraInterpSpeed | 12 | |
| Aim | CrosshairTraceDistance | 10000 | |

## D-3. DA_PlayerInput

1. `Content/Data/Player/`에서 우클릭 → **Miscellaneous → Data Asset** → `HBPlayerInputConfig` → 이름 `DA_PlayerInput`.
2. 값을 채운다.

| 필드 | 값 |
|---|---|
| DefaultMappingContext | `IMC_Default` |
| MoveAction | `IA_Move` |
| LookAction | `IA_Look` |
| JumpAction | `IA_Jump` |
| SprintAction, AimAction, FireAction, ReloadAction, InteractAction | 비워 둔다 |

**주의:** 드롭다운에 템플릿 에셋(`Content/ThirdPerson/Input/`)도 같은 이름으로 나온다. 항목에 마우스를 올려 경로가 `/Game/Player/Input/`인지 확인하고 고른다. 콘텐츠 브라우저에서 에셋을 선택한 뒤 필드 옆의 화살표(Use Selected Asset) 버튼을 누르면 헷갈리지 않는다.

### D-2·D-3 확인

- [ ] `DA_PlayerInput`의 네 필드가 모두 `/Game/Player/Input/` 경로다.

## D-4. BP_HBPlayerCharacter

### D-4-1. 블루프린트 만들기

1. `Content/Player/`에서 우클릭 → **Blueprint Class**.
2. **All Classes**를 펼쳐 `HBPlayerCharacter`를 검색해 부모로 고른다.
3. 이름을 `BP_HBPlayerCharacter`로 한다.

### D-4-2. 메시

Components 패널에서 **Mesh (CharacterMesh0)** 를 선택한다.

| 항목 | 값 |
|---|---|
| Skeletal Mesh Asset | `SKM_Manny` (`Content/Characters/Mannequins/Meshes/`) |
| Anim Class | `ABP_Manny` (`Content/Characters/Mannequins/Animations/`) |
| Location | (0, 0, -96) |
| Rotation | (0, 0, -90), 즉 Yaw -90 |

Location Z -96은 캡슐 반높이(코드에서 96으로 설정)만큼 내려 발을 캡슐 바닥에 맞추는 값이다. Yaw -90은 마네킹이 +Y를 보도록 만들어져 있어서 캐릭터 정면(+X)에 맞추는 값이다. 뷰포트에서 메시의 발이 캡슐 바닥에 닿고, 파란 화살표(정면) 방향을 보는지 확인한다.

`ABP_Manny`는 템플릿 애님 BP를 임시로 쓰는 것이다. 3주차에 `UHBPlayerAnimInstance` 기반으로 바꾼다.

### D-4-3. 데이터 에셋 지정

툴바의 **Class Defaults**를 누르고 Details에서 `Player|Data`를 찾는다.

| 항목 | 값 |
|---|---|
| Player Stats | `DA_Player_Default` |
| Input Config | `DA_PlayerInput` |

### D-4-4. 하지 않는 것

- 이벤트 그래프에 로직을 넣지 않는다.
- SpringArm 길이·오프셋, 카메라 FOV, Max Walk Speed를 블루프린트에서 고치지 않는다. `BeginPlay`의 `ApplyPlayerStats()`가 `DA_Player_Default` 값으로 덮어쓴다. 값을 바꾸려면 `DA_Player_Default`를 고친다.

Compile → Save.

### D-4 확인

- [ ] Compile 경고·오류가 없다.
- [ ] 뷰포트에서 메시가 캡슐 안에 서 있고 정면을 본다.
- [ ] SpringArm과 FollowCamera가 컴포넌트 목록에 있다 (C++에서 만든 것이라 상속 표시가 붙는다).

## D-5. 테스트용 GameMode와 맵

`DefaultEngine.ini`와 Project Settings의 Maps & Modes, 공용 맵은 건드리지 않는다. 테스트 맵에서만 GameMode Override로 건다.

### D-5-1. BP_HBGameMode_PlayerTest

1. `Content/Player/`에서 우클릭 → **Blueprint Class** → All Classes에서 `HBGameMode` → 이름 `BP_HBGameMode_PlayerTest`.
2. Class Defaults에서 다음을 확인·지정한다.

| 항목 | 값 | 비고 |
|---|---|---|
| Default Pawn Class | `BP_HBPlayerCharacter` | 이것만 바꾼다 |
| Player Controller Class | `HBPlayerController` | C++ 생성자가 지정. 그대로 둔다 |
| Player State Class | `HBPlayerState` | 그대로 |
| Game State Class | `HBGameState` | 그대로 |
| Game Rules, Rush Data | 비워 둔다 | Core 담당. 이번 주 테스트에는 필요 없다 |

Compile → Save.

정식 `BP_HBGameMode`가 생기면(A-2) 이 테스트용 GameMode는 지우거나 정식 것으로 바꾼다.

### D-5-2. L_Test_Player 만들기

1. **File → New Level → Basic**. 바닥, 조명, 하늘이 들어 있는 템플릿이다.
2. **File → Save Current Level As** → `Content/Maps/Test/L_Test_Player`.

### D-5-3. 테스트 지형 배치

**Place Actors** 패널(또는 툴바의 `+` → Shapes)의 `Cube`를 늘리고 회전해서 만든다. 아래 수치는 엔진 기본값 기준으로, 통과와 실패가 모두 보이도록 고른 값이다.

| 지형 | 만드는 방법 | 확인할 것 | 기준 (엔진 기본값) |
|---|---|---|---|
| 계단 | 높이 30cm 큐브를 계단식으로 5단 | 걸어서 올라간다 | Max Step Height 45 |
| 높은 턱 | 높이 60cm 큐브 1개 | 걸어서는 막히고 점프하면 올라간다 | Jump Z Velocity 420 → 최고 약 90cm |
| 못 넘는 벽 | 높이 150cm 큐브 1개 | 점프해도 못 올라간다 | |
| 완만한 경사 | 큐브를 Pitch 30도로 회전 | 걸어서 올라간다 | Walkable Floor Angle 약 44.8도 |
| 급한 경사 | 큐브를 Pitch 50도로 회전 | 미끄러져 못 올라간다 | |

점프 높이가 낮게 느껴지는 것은 엔진 기본값(420) 때문이다 (템플릿은 700). 1주차 코드 문서 6절대로, 값을 바꾸려면 데이터 명세에 필드를 추가해야 하므로 팀에 먼저 묻는다.

### D-5-4. PlayerStart

- 템플릿에 있는 PlayerStart 외에 하나 이상 더 배치해 **2개 이상**으로 만든다. 2인 리슨 서버(E단계)에서 두 캐릭터가 겹쳐 스폰되지 않게 하기 위해서다.
- 서로 3m 이상 떨어뜨리고, 바닥보다 약간 위에 둔다. 뷰포트에 `BAD size` 표시가 뜨면 다른 물체와 겹친 것이다.

### D-5-5. GameMode Override

1. **Window → World Settings**.
2. **GameMode Override** = `BP_HBGameMode_PlayerTest`.
3. 바로 아래 Selected GameMode를 펼쳐 Default Pawn Class가 `BP_HBPlayerCharacter`인지 확인한다.

저장한다.

## 혼자 PIE 확인

툴바의 Play 옆 메뉴에서 Net Mode를 **Play Standalone**, Number of Players를 1로 두고 실행한다. `Play From Here`가 아닌 기본 Play로 실행해야 PlayerStart에서 스폰된다.

- [ ] `BP_HBPlayerCharacter`로 스폰된다 (마네킹이 보인다).
- [ ] WASD로 카메라 기준 앞뒤좌우로 움직이고, 캐릭터가 이동 방향을 본다.
- [ ] 마우스로 시점이 돈다. 위아래 방향이 맞다.
- [ ] 스페이스로 점프한다. 60cm 턱은 오르고 150cm 벽은 못 오른다.
- [ ] 계단과 30도 경사는 걸어서 오르고, 50도 경사는 못 오른다.
- [ ] 카메라가 오른쪽 어깨 뒤에 있다 (암 300, 오프셋 (0, 60, 20), FOV 90).
- [ ] `DA_Player_Default`의 `WalkSpeed`를 바꾸면 이동 속도가 따라 바뀐다 (확인 후 450으로 되돌린다).
- [ ] Output Log에 `LogHBPlayer` Error가 없다.

### 안 될 때

| 증상 | 확인할 곳 |
|---|---|
| 캐릭터 대신 카메라만 떠다닌다 | World Settings의 GameMode Override, GameMode의 Default Pawn Class |
| 스폰은 되는데 안 움직인다 | Output Log의 `LogHBPlayer` Error. `BP_HBPlayerCharacter`의 Input Config, `DA_PlayerInput`의 필드 |
| 일부 키만 안 된다 | `IMC_Default`의 해당 매핑이 `/Game/Player/Input/`의 IA를 가리키는지 |
| W를 누르면 옆으로 간다 | W·S의 Swizzle 모디파이어 |
| 마우스 상하가 반대다 | `IA_Look` 매핑의 Negate Y 체크 |
| 메시가 땅에 묻히거나 떠 있다 | Mesh Location Z (-96) |
| 캐릭터가 옆을 보고 걷는다 | Mesh Rotation Yaw (-90) |

## 커밋

C++과 나눠 에셋만 커밋한다 (작업 목록 F-1). 커밋 전 `git status`로 다음을 확인한다.

- 이번에 만든 에셋만 들어간다: `Content/Player/`, `Content/Data/Player/`, `Content/Maps/Test/`.
- `Content/ThirdPerson/`, `Content/Characters/`, `Config/`의 변경이 섞여 있지 않다. 에디터가 열어 보기만 한 에셋을 다시 저장한 경우가 있으므로, 섞여 있으면 되돌린다.
- 루트의 빈 파일 `claude`는 넣지 않는다.

커밋 예: `[Asset] 플레이어 입력·데이터 에셋, 캐릭터 블루프린트, 테스트 맵 추가`

다음은 2인 리슨 서버 확인(E-1 ~ E-5)이다.
