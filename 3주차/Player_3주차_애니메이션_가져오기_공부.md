# Player 파트(Part 2) 3주차 애니메이션 가져오기 공부

작성일: 2026-12-21 (월) · 담당: Part 2 Player · 관련 작업: `Player_3주차_작업_목록.md` C-0 ~ C-3

Lyra Starter Game의 소총 애니메이션 33개를 BossRush로 가져온 과정을 정리했다. 무엇을 했는지와 엔진에서 왜 그렇게 동작하는지를 같이 적었다.

결과: `feature/Player/anim` `f7d9788` `[Asset] Lyra 소총 애니메이션 리타겟 추가` (33개, 12MB)

## 0. 전체 흐름

```
[Lyra 프로젝트]                       [BossRush]
애니메이션 33개 고르기
   │ Migrate (복사, 경로 유지)
   └──────────────────────────────▶ /Game/00_Migrate/ (원본 사본)
                                     /Game/Characters/Heroes/ (Lyra 스켈레톤·메시)
                                        │ Retarget Animations (복제 + 스켈레톤 교체)
                                        ▼
                                     /Game/Player/Animations/ (우리 스켈레톤용 복사본 33개)
                                        │ AO 기준 자세 참조 교체
                                        │ 원본·Lyra 폴더 삭제, 리디렉터 정리
                                        ▼
                                     [Asset] 커밋 (Git LFS)
```

## 1. 먼저 알아야 할 개념: 스켈레톤, 메시, 애니메이션

### 세 에셋의 관계

| 에셋 | 접두사 | 하는 일 |
|---|---|---|
| **Skeleton** | `SK_` | 뼈 이름과 부모-자식 구조(계층)의 목록. 실제 모양은 없다 |
| **Skeletal Mesh** | `SKM_` | 눈에 보이는 몸. 정점이 어느 뼈를 따라 움직일지(스키닝) 정보가 있고, **하나의 Skeleton을 참조**한다 |
| **AnimSequence** | `MM_` 등 | 시간에 따라 각 뼈가 어떻게 움직이는지 기록한 데이터. **하나의 Skeleton을 참조**한다 |

- 애니메이션은 메시가 아니라 **스켈레톤에 묶인다.** 같은 스켈레톤을 쓰는 메시라면 어느 것이든 그 애니메이션을 재생할 수 있다.
- 반대로 뼈 구조가 똑같아도 **스켈레톤 에셋이 다르면** 엔진은 다른 스켈레톤으로 본다. Lyra의 `SK_Mannequin`과 우리 `SK_Mannequin`이 이 경우다. 이름도 뼈도 같지만 경로가 다른 별개의 에셋이라, Lyra 애니메이션은 우리 메시에서 바로 재생되지 않는다. 그래서 리타겟이 필요했다.

### 에셋 경로와 참조

- `/Game/`은 프로젝트의 `Content/` 폴더다. `/Game/Player/Animations/MM_Rifle_Fire`의 실제 파일은 `Content/Player/Animations/MM_Rifle_Fire.uasset`이다.
- `/Script/모듈이름`은 **C++ 모듈**이다 (`/Script/Engine`, `/Script/LyraGame`). `.uasset` 파일이 아니라 컴파일된 코드다.
- 에셋은 다른 에셋을 **경로 문자열로 참조**한다. 그래서 `.uasset` 파일을 텍스트로 검색하면 무엇을 참조하는지 대략 알 수 있다. 이번 작업에서 `grep -a "/Game/"`로 참조를 확인한 방법이 이것이다.
- 탐색기에서 파일을 옮기거나 이름을 바꾸면 다른 에셋 안에 적힌 경로가 따라 바뀌지 않아 **참조가 깨진다.** 에셋 이동은 에디터 안에서 한다.

## 2. 애니메이션 고르기

### 이름 규칙 (Lyra)

- `MM_` = 남성 마네킹(Manny), `MF_` = 여성(Quinn)
- `Rifle_` = 소총 자세
- `Idle_Hipfire` = 허리 사격 자세로 서 있기, `Idle_ADS` = 조준(Aim Down Sights) 자세로 서 있기
- `_Fwd/_Bwd/_Left/_Right` = 앞·뒤·왼쪽·오른쪽
- `_Start/_Stop/_Pivot` = 출발, 멈춤, 방향 전환 순간
- `_AO_XY` = 에임 오프셋 포즈. X는 좌우(L/C/R), Y는 상하(U/C/D). `LB`, `RB`는 뒤쪽 대각선

### 고르는 기준

우리 설계(3주차 D, E, F)에 필요한 것만 골랐다.

- **평상시:** 몸이 이동 방향으로 돌아가는 방식(Orient Rotation to Movement)이라 **앞으로 뛰는 애니메이션 하나**면 된다. 방향은 몸이 돌아서 해결한다.
- **조준 중:** 몸이 카메라 방향으로 고정되고 다리만 여러 방향으로 움직이는 **스트레이프(Strafe)** 방식이라 4방향이 필요하다.
- **Start/Stop/Pivot은 뺐다.** Lyra는 "멈출 지점까지 남은 거리"에 맞춰 애니메이션 재생 위치를 고르는 **거리 매칭(Distance Matching)**을 쓴다. 이런 전환 애니메이션은 그 구조에서만 의미가 있다. 우리는 블렌드 스페이스 하나로 단순하게 간다.
- **Lyra 이동에는 대각선이 없다.** 4방향만 있고 사이 각도는 엔진이 두 애니메이션을 섞어서(블렌드) 만든다. Lyra는 여기에 **방향 보정(Orientation Warping)**을 더해 다리 방향을 맞춘다.

### 블렌드 스페이스 (D-3에서 만들 것)

- 입력값(속도, 방향 등)에 따라 여러 애니메이션을 **비율로 섞는** 에셋이다.
- 1D는 축 하나(속도), 2D는 축 두 개(방향 × 속도)다.
- 예: 조준 중 방향이 45°면 `Walk_Fwd`와 `Walk_Right`를 반씩 섞어 대각선 걸음을 만든다.

### 가져온 33개

| 묶음 | 애니메이션 |
|---|---|
| 이동 (7) | `MM_Rifle_Idle_Hipfire`, `Jog_Fwd`, `Idle_ADS`, `Walk_Fwd`, `Walk_Bwd`, `Walk_Left`, `Walk_Right` |
| 점프 (6) | `MM_Rifle_Jump_Start`, `Start_Loop`, `Apex`, `Fall_Loop`, `Fall_Land`, `RecoveryAdditive` |
| 에임 오프셋 조준 (9) | `MM_Rifle_Idle_ADS_AO_` + CC, CU, CD, LC, LU, LD, RC, RU, RD |
| 에임 오프셋 평상시 (9) | `MM_Rifle_Idle_Hipfire_AO_` + 같은 9개 |
| 사격·재장전 (2) | `MM_Rifle_Fire` (Mesh Space Additive), `MM_Rifle_Reload` |

## 3. Migrate: 프로젝트 사이에서 에셋 복사하기

### Migrate가 하는 일

1. 고른 에셋과 그 에셋이 **참조하는 에셋을 모두**(의존성) 찾아 목록으로 보여 준다.
2. 체크된 에셋을 대상 프로젝트의 `Content/`에 **같은 경로 그대로** 복사한다.
   - Lyra `/Game/Characters/Heroes/...`는 BossRush에서도 `/Game/Characters/Heroes/...`가 된다.
   - 그래서 대상 폴더를 `Content/` 자체로 골라야 한다. 하위 폴더를 고르면 경로가 꼬인다.
3. 경로가 그대로라서 복사된 에셋끼리 참조가 이어진다.

### 왜 이렇게 준비했나

| 준비 | 이유 |
|---|---|
| 같은 엔진 버전 (5.5) | `.uasset`은 저장한 엔진 버전의 형식으로 저장된다. 더 높은 버전에서 저장한 에셋은 낮은 버전에서 열 수 없다 |
| BossRush 에디터 닫기 | 에디터가 열려 있으면 들어온 파일을 바로 인식하지 못하거나, 메모리에 있는 같은 경로의 에셋과 충돌할 수 있다 |
| Lyra 안에 `00_Migrate` 폴더를 만들어 모으기 | 필요한 것만 한 번에 고르기 편하다 |

### 의존성 목록에서 남긴 것과 뺀 것

| 에셋 | 결정 | 이유 |
|---|---|---|
| 애니메이션 33개 | 남김 | 실제로 쓸 것 |
| Lyra `SK_Mannequin` | 남김 | 애니메이션이 참조하는 스켈레톤. 없으면 애니메이션을 열 수 없다 |
| Lyra `SKM_Manny` | 남김 | 리타겟할 때 **Source**(원본 메시)로 필요. 스켈레톤의 미리보기 메시라 목록에 자동으로 들어온다 |
| 머티리얼, 텍스처, Physics Asset | 뺌 | 메시 외형과 물리. 리타겟에는 불필요 (미리보기만 회색으로 보인다) |
| `ABP_Manny_PostProcess` | 뺌 | 메시에 붙은 후처리 애님 블루프린트. 리타겟에 불필요 |
| `AN_FootPlant_*` (노티파이) | 뺌 | Lyra 발소리·이펙트용 |
| `FootFXAnimModifier` 등 (AnimModifier) | 뺌 | 에디터에서 애니메이션에 노티파이나 커브를 자동으로 붙이는 도구. 재생과 무관 |
| `UniformIndexableCurveCompressionSettings` | 뺌 | 거리 매칭용 커브 압축 설정. 우리는 거리 매칭을 쓰지 않는다. `Jump_Fall_Land` 하나만 참조했다 |
| IK Rig, IK Retargeter | 뺌 | 리타겟할 때 BossRush에서 자동 생성 |

### 개념: 노티파이 (Anim Notify)

- 애니메이션의 특정 시간에 **이벤트를 일으키는 표시**다. 예: 발이 땅에 닿는 프레임에 발소리 재생.
- 블루프린트 노티파이(`AN_...`)는 에셋이라 Migrate로 옮겨진다.
- **C++ 노티파이는 옮겨지지 않는다.** Lyra 애니메이션 일부는 `/Script/LyraGame`의 C++ 클래스를 쓰는데, BossRush에는 그 C++ 모듈이 없다. 그래서 처음 열 때 로그에 "종속 패키지를 사용할 수 없다"는 경고가 나왔다.
- 결과적으로 리타겟한 복사본에는 이런 참조가 남지 않았다.

### 개념: 애니메이션 압축

- 애니메이션은 원본 키 데이터를 그대로 쓰지 않고 **압축한 데이터**로 재생한다. 압축 결과는 DDC(Derived Data Cache)에 캐시된다.
- 다른 프로젝트에서 처음 열면 캐시가 없어 다시 압축한다. 로그의 `Building compressed animation data`가 이 작업이다.
- 압축 설정 에셋(Curve Compression Settings)이 비어 있으면 프로젝트 기본 설정을 쓴다.

## 4. 리타겟 (Retarget)

### 왜 필요했나

뼈 구조가 같아도 스켈레톤 에셋이 달랐기 때문이다 (1절). 리타겟은 **애니메이션을 다른 스켈레톤용으로 다시 만드는 작업**이다.

### UE5 리타겟의 구성 요소

| 에셋 | 내용 |
|---|---|
| **IK Rig** (`IK_`) | 한 스켈레톤의 뼈를 **체인**(척추, 왼팔, 오른다리 등)으로 묶은 정의. 리타겟 루트(보통 `pelvis`)도 지정한다 |
| **IK Retargeter** (`RTG_`) | Source IK Rig와 Target IK Rig의 **체인을 짝지은 것**. 예: Source의 LeftArm 체인 → Target의 LeftArm 체인 |

- 리타겟터는 체인 단위로 뼈의 회전을 옮기고, 비율이 다르면 IK로 손발 위치를 보정한다.
- 뼈 구조가 같으면 체인을 자동으로 찾을 수 있다. 이번에 쓴 **자동 생성**이 이것이고, `IK_AutoGeneratedSource`, `IK_AutoGeneratedTarget`, `RTG_AutoGenerated`가 생겼다.

### Retarget Animations 창에서 한 것

- **Source**는 Lyra `/Game/Characters/Heroes/Mannequin/Meshes/SKM_Manny`, **Target**은 우리 `/Game/Characters/Mannequins/Meshes/SKM_Manny`. 메시를 고르지만 실제로는 각 메시의 스켈레톤이 쓰인다. 이름이 같아 헷갈리므로 경로로 구분한다.
- 이 창의 버튼 두 개는 하는 일이 다르다.
  - **Export Retarget Assets:** 자동 생성한 IK Rig와 Retargeter를 파일로 저장한다. 하지 않아도 된다. 이번에는 저장했다가 지웠다 (Source IK Rig가 Lyra 메시를 참조해서 Lyra 폴더를 지우면 깨진다).
  - **Export Animations:** 애니메이션을 **복제하고 스켈레톤을 Target 것으로 바꾼 복사본**을 만든다. 실제로 필요한 것은 이것이다.
- 로그의 `Duplicate and Retarget - New Asset Created`가 복사본을 만들었다는 기록이다.

### 알아 둘 대안: Compatible Skeletons

- 스켈레톤 에셋 설정에 "이 스켈레톤과 호환된다"고 등록하는 기능이다.
- 등록하면 복사본 없이 다른 스켈레톤의 애니메이션을 그대로 재생할 수 있다. 뼈 이름과 구조가 같을 때만 제대로 동작한다.
- 이번에는 Lyra 스켈레톤을 프로젝트에 남기지 않으려고 리타겟을 택했다.
- 나중에 캐릭터 외형을 바꿀 때 새 캐릭터가 "같은 구조, 별도 스켈레톤"이면 이 방법을 쓴다 (아래 12절).

## 5. 저장: 메모리와 디스크

### 무슨 일이 있었나

리타겟한 뒤 `Content/Player/Animations/` 폴더가 **비어 있었다.**

### 이유

- 에디터에서 에셋을 만들거나 고치면 먼저 **메모리에만** 생긴다. 이런 에셋을 "더러운(dirty) 패키지"라고 하고, 콘텐츠 브라우저 아이콘에 `*` 표시가 붙는다.
- **Save**를 해야 `.uasset` 파일로 디스크에 쓰인다.
- 자동 저장본은 `Saved/Autosaves/`에 따로 생긴다. 에디터가 갑자기 꺼질 때 복구하는 용도이고 `Content/`에 저장된 것이 아니다.
- **Save All**(`Ctrl+Shift+S`)을 하고 나서야 33개가 생겼다.

### 교훈

- 에디터 작업이 끝나면 git이나 탐색기로 확인하기 **전에 Save All을 먼저** 한다.
- 에디터 로그(`Saved/Logs/BossRush.log`)를 보면 무엇이 만들어지고 저장됐는지 확인할 수 있다.

## 6. Additive 애니메이션과 에임 오프셋

### Additive (덧셈) 애니메이션

- 일반 애니메이션은 **자세 자체**를 담는다. 재생하면 원래 자세를 덮어쓴다.
- Additive 애니메이션은 **기준 자세에서 얼마나 달라졌는지(차이)**만 담는다. 다른 애니메이션 위에 **더해서** 쓴다.
- 예: 걷는 중에 사격 반동만 상체에 더하기, 서 있는 자세에 조준 각도만 더하기.

### 두 가지 공간

| 종류 | 차이를 계산하는 기준 | 주로 쓰는 곳 |
|---|---|---|
| **Local Space** | 각 뼈의 부모 뼈 기준 | 일반적인 추가 동작 |
| **Mesh Space** | 캐릭터 전체(메시) 기준 | **에임 오프셋**, 몸 전체 방향이 중요한 동작 |

- 에임 오프셋은 "위를 본다"가 몸이 어떻게 기울어져 있든 화면 기준으로 위여야 해서 **Mesh Space**를 쓴다.
- `MM_Rifle_Fire`도 **Mesh Space Additive**였다 (에디터에서 확인). F-2에서는 일반 `Apply Additive`가 아니라 **`Apply Mesh Space Additive`** 노드로 얹는다.

### 기준 자세 (Base Pose)

- Additive 애니메이션은 "무엇과의 차이인가"를 정하는 **기준 자세 애니메이션**을 참조한다 (Additive Settings의 Base Pose Animation).
- Lyra AO 포즈는 각 묶음의 `_AO_CC`(가운데를 보는 자세)를 기준으로 삼는다. 예: `ADS_AO_CU` = "`ADS_AO_CC`에서 위를 본 만큼의 차이".

### 에임 오프셋 (E-1에서 만들 것)

Pitch(상하) × Yaw(좌우) 격자에 포즈 9개를 놓은 2D 블렌드 스페이스다.

```
          Yaw -90    0     +90
Pitch +90   LU      CU      RU
Pitch   0   LC      CC      RC
Pitch -90   LD      CD      RD
```

플레이어가 보는 각도에 따라 9개를 섞고, 그 결과(차이)를 이동 애니메이션 위에 더한다. 그래서 걸으면서도 상체가 조준 방향을 따라간다.

## 7. 문제 1: AO 기준 자세가 원본을 가리킴

### 무슨 일이 있었나

리타겟한 AO 포즈 16개가 기준 자세로 **복사본 `_AO_CC`가 아니라 원본 `/Game/00_Migrate/..._AO_CC`**를 가리켰다.

### 왜 위험했나

원본 폴더를 지우면 기준 자세가 없어져 16개 포즈의 Additive 계산이 깨진다. 에임 오프셋이 동작하지 않는다.

### 원인 (추정)

리타겟은 애니메이션의 **뼈 데이터와 스켈레톤 참조**를 바꾼다. 그런데 애니메이션이 다른 애니메이션을 가리키는 참조(기준 자세)는 복사본으로 바꿔 주지 않은 것으로 보인다. 33개를 한 번에 리타겟해도 마찬가지였다 (작업 전에는 한 번에 하면 이어질 거라고 예상했지만 아니었다).

### 해결: Replace References (참조 교체)

1. 원본 `00_Migrate/..._AO_CC`를 삭제하려고 하면 "참조가 있다"는 창이 뜬다.
2. **Replace References**를 고르고 교체 대상으로 복사본 `Player/Animations/..._AO_CC`를 지정한다. 이름이 같은 에셋이 두 개 보이므로 경로로 고른다.
3. 엔진이 원본을 참조하던 모든 에셋(AO 포즈 8개)의 참조를 복사본으로 바꾸고 원본을 지운다.

에디터에서는 이 기능을 **Consolidate**라고도 부른다. 여러 에셋을 하나로 합칠 때도 쓴다.

### 개념: 리디렉터 (Redirector)

- 에셋을 지우거나 옮기면 엔진은 원래 경로에 **"이제 저쪽을 보세요"라는 작은 안내 파일**(`ObjectRedirector`)을 남긴다.
- 아직 저장하지 않은 에셋이나 다른 사람 컴퓨터에 있는 에셋이 옛 경로를 참조해도 깨지지 않게 하려는 장치다.
- 이번에 원본 CC 두 개가 1.3KB짜리 파일로 남은 것이 이것이다.
- **Fix Up Redirectors**는 리디렉터를 참조하는 에셋을 모두 새 경로로 다시 저장하고 리디렉터를 지운다.
- 팀 작업에서는 리디렉터를 커밋하지 않도록, 에셋을 옮긴 뒤 Fix Up Redirectors를 하는 습관이 좋다.

## 8. 문제 2: "메모리에서 참조됨" 때문에 삭제 실패

### 무슨 일이 있었나

`00_Migrate`를 지우려고 하자 남은 원본 31개가 각각 **메모리 참조 1개**로 잡혀 지워지지 않았다. 에디터를 재시작해도 같았다.

### 삭제 창이 참조를 보는 방법

- **디스크 참조:** 다른 `.uasset` 파일이 이 에셋 경로를 참조하는지 (에셋 레지스트리 기준)
- **메모리 참조:** 지금 에디터 메모리에 있는 어떤 객체가 이 에셋을 붙잡고 있는지
  - 흔한 원인: 열려 있는 에셋 편집 창, Undo 기록, 진행 중인 작업 (압축, 썸네일 생성 등)

### 원인

정확히 밝히지 못했다. 재시작 뒤에도 남았으니 Undo 기록은 아니다. 원본을 다시 불러오면서 진행된 압축이나 썸네일 작업이 붙잡고 있었던 것으로 짐작한다.

### 해결

1. 디스크에서 **`00_Migrate`와 `Characters/Heroes`를 참조하는 파일이 없는지** 직접 확인했다 (`Player/` 아래 포함).
2. 두 폴더가 **한 번도 커밋되지 않은 파일**(git `??`)인 것도 확인했다.
3. **에디터를 닫은 상태에서** 디스크에서 지웠다.

에디터 밖에서 에셋을 지우는 것은 원래 피해야 한다. 다른 에셋이 참조하면 깨지기 때문이다. 이번에는 **참조가 없다는 것을 확인했기 때문에** 안전했다.

### 삭제 순서

`Characters/Heroes`(Lyra 스켈레톤)를 먼저 지우려 하면 `00_Migrate`의 원본 애니메이션들이 그 스켈레톤을 참조하고 있어서 막힌다. **참조하는 쪽(`00_Migrate`)을 먼저, 참조되는 쪽(`Heroes`)을 나중에** 지운다.

### 덧붙임: 템플릿 포즈 에셋의 오래된 참조

`Characters/Mannequins/Rigs/Poses/`의 포즈 에셋들이 `/Game/Characters/Heroes/.../SKM_Manny`를 참조하고 있었다. 템플릿 마네킹이 원래 Lyra에서 온 흔적이다. Migrate하기 전부터 없는 경로를 가리키던 **원래 끊어진 참조**라 그대로 두었다. `Heroes`를 지울 때 이 포즈 에셋만 목록에 보이면 Force Delete해도 되고, Replace References는 누르지 않는다 (공용 폴더 파일이 바뀐다).

## 9. 커밋: Git LFS

- `.uasset`은 바이너리 파일이라 이 레포는 **Git LFS**로 관리한다 (`.gitattributes`, `git check-attr filter` → `lfs`).
- git에는 **포인터 파일**(파일 해시와 크기만 적힌 작은 텍스트)만 저장되고, 실제 내용은 LFS 서버에 올라간다.
  - 그래서 `git show HEAD:파일.uasset`을 보면 `version https://git-lfs.github.com/spec/v1 ...`만 나온다.
- 커밋에서 뺀 것:
  - `BossRush.uproject`: 에디터가 `AdditionalDependencies`를 자동으로 넣는다. Develop에서 지우기로 한 변경 (`8624f18`)
  - `Config/DefaultEditor.ini`: 에디터 미리보기 설정이 자동으로 바뀐다. Core 담당 파일

## 10. 다음에 할 때 체크리스트

1. 두 프로젝트 엔진 버전이 같은지 확인한다.
2. 받는 쪽 에디터를 닫는다.
3. Migrate 목록에서 애니메이션, 스켈레톤, Source 메시만 남긴다. C++ 노티파이는 어차피 옮겨지지 않는다.
4. 대상 폴더는 `Content/` 자체로 고른다.
5. Retarget Animations에서 **Export Animations**로 복사본을 만든다. Source와 Target은 경로로 구분한다.
6. **Save All**.
7. 복사본을 확인한다.
   - 스켈레톤이 우리 것인지
   - Additive 애니메이션의 **기준 자세가 복사본을 가리키는지**
   - 노티파이가 깨지지 않았는지
8. 원본이 남아 있으면 **Replace References**로 참조를 옮긴 뒤 지운다.
9. 남은 임시 폴더를 지운다 (참조하는 쪽 먼저) → **Fix Up Redirectors** → Save All.
10. 에디터를 닫고 파일 참조와 `git status`를 확인한 뒤 `[Asset]`으로 커밋한다.

## 11. 아직 확인하지 않은 것

- AO 포즈를 에디터에서 열어 미리보기 자세가 정상인지 (E-1에서 확인)
- 걷기 애니메이션의 실제 이동 속도가 우리 속도(450, 270)와 맞는지 (D-4에서 확인)

## 12. 나중에 캐릭터 외형을 바꿀 때

| 새 캐릭터 | 할 일 | 다시 할 작업 |
|---|---|---|
| 우리 `SK_Mannequin`을 그대로 사용 | `BP_HBPlayerCharacter`의 메시만 교체 | 없음 (소켓 위치만 확인) |
| 뼈 구조가 같고 스켈레톤 에셋은 별도 | 새 스켈레톤의 **Compatible Skeletons**에 우리 `SK_Mannequin` 추가, 소켓 다시 달기 | 소켓 |
| 스켈레톤이 다름 (Paragon, UE4 마네킹) | 보이지 않는 Manny에서 `ABP_HBPlayer`를 돌리고, 보이는 메시는 **`Retarget Pose From Mesh`** 노드로 자세를 따라 하게 함 | 리타겟터 설정, 손 위치 보정 |

- `UHBPlayerAnimInstance`(D-1)가 계산하는 값(속도, 방향, 조준, Pitch/Yaw)은 스켈레톤과 상관없어서 어느 경우든 그대로 쓴다.
- 스켈레톤에 묶이는 것(애니메이션, 블렌드 스페이스, AO, ABP 그래프, 소켓)은 `Content/Player/Animations/`에 모여 있어서 바꿀 범위가 이 폴더로 정해진다.
- 그래서 캐릭터를 고를 때 1, 2번 경우인지 먼저 확인한다 (`에셋_후보_목록.md` 1-1절 "사기 전에 확인하는 방법").
