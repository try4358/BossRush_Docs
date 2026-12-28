# Player 파트(Part 2) 3주차 남은 작업: 무기 연결 에디터 작업

작성일: 2026-12-28 (월) · 담당: Part 2 Player · 관련 항목: F-2, F-3, H-3의 남은 확인

- 브랜치: `feature/Player/weapon` (Develop `8a6ee84`에서 땀)
- 고치는 에셋: `Content/Player/BP_HBPlayerCharacter` 하나
- C++ 변경 없음

`BP_HBPlayerCharacter`에는 로직을 넣지 않는 것이 원칙이지만(1주차 D-4), 무기 연결은 예외로 한다. Player C++에서 Combat 헤더를 include하지 않기로 했기 때문이다 (안건 2, F-2의 12/25 결정).

**임시로 정한 것:** 시작 무기는 AR이고, 캐릭터가 `BeginPlay`에서 직접 만든다. Combat 테스트 캐릭터 `BP_Test_CombatCharacter`도 서버에서 `BP_Weapon_AR`을 만드는 구성이다. 무기 지급을 다른 파트가 맡게 되면 2절을 지운다.

## 0. 시작 전

- [ ] 에디터를 닫고 빌드한 뒤 연다. Develop에서 Combat 헤더가 바뀌었다.
- [ ] `Config/DefaultEditor.ini`는 커밋하지 않는다 (에디터 프리뷰 설정).

## 1. 무기 컴포넌트 추가

1. `BP_HBPlayerCharacter`를 연다.
2. Components 패널 → **Add** → `HBWeapon`을 검색해 추가하고, 이름을 `HBWeapon`으로 한다.
3. Details의 `Weapon Socket Name`이 `WeaponSocket_R`인지 본다. 고치지 않는다.

사격·재장전 입력은 C++이 `IHBWeaponHandler`로 이 컴포넌트를 찾아 넘긴다. 블루프린트에서 입력을 따로 연결하지 않는다.

## 2. 시작 무기 만들고 장착하기 (서버만)

### 변수

| 이름 | 타입 | 기본값 |
|---|---|---|
| `DefaultWeaponClass` | HBWeaponActor → **Class Reference** | `BP_Weapon_AR` (Compile 뒤 지정) |
| `SpawnedWeapon` | HBWeaponActor → **Object Reference** | 없음 |

### 이벤트 그래프: BeginPlay

`Event BeginPlay`에 부모 호출 노드(`Parent: BeginPlay`)가 있으면 지우지 말고 그 뒤에 잇는다.

1. `Event BeginPlay` → **Switch Has Authority**
2. **Authority** 핀 → **Spawn Actor from Class**

   | 핀 | 값 |
   |---|---|
   | Class | `DefaultWeaponClass` |
   | Spawn Transform | `Get Actor Transform` |
   | Collision Handling Override | Always Spawn, Ignore Collisions |
   | Owner | `Self` |
   | Instigator | `Self` |

3. Return Value를 **Set SpawnedWeapon**에 넣는다.
4. `HBWeapon` → **Set Equipped Weapon** (In Weapon Actor = `SpawnedWeapon`)

**Remote** 핀은 비워 둔다. 클라이언트에서도 만들면 무기가 두 개가 된다. 손 소켓에 붙이는 것은 `SetEquippedWeapon`이 한다.

### 이벤트 그래프: EndPlay

무기는 별도 액터라 캐릭터가 사라져도 같이 지워지지 않는다. 리스폰 때 남지 않게 지운다.

1. `Event End Play` → **Switch Has Authority** → Authority
2. **Is Valid** (`SpawnedWeapon`) → Is Valid 핀 → **Destroy Actor** (Target = `SpawnedWeapon`)

## 3. 사격 몽타주 연결

1. Components에서 `HBWeapon`을 고르고 Details 맨 아래 Events의 **On Weapon Fired** 옆 `+`를 누른다.
2. 생긴 이벤트 → **Play Anim Montage** (Target = Self, Anim Montage = `AM_Player_Rifle_Fire`)

- `Switch Has Authority`를 넣지 않는다. 이 이벤트는 모든 화면에서 불리고, 각 화면이 자기 쪽에서 재생해야 한다.
- 재장전 몽타주는 연결하지 않는다. C++이 재장전 태그를 보고 이미 재생한다.

Compile → Save.

**연사할 때 동작이 거의 안 보이면** `AM_Player_Rifle_Fire`의 Blend In Time을 본다. AR은 0.1초마다 몽타주를 다시 시작하므로 Blend In이 그보다 길면 동작이 다 나오기 전에 끊긴다. Blend In 0, Blend Out 0.1부터 해 본다.

## 4. 확인

맵 `L_Test_Player`, Net Mode = Play As Listen Server, Number of Players = 2.

Play를 누르기 **전에** 에디터 Output Log의 명령창에 `Log LogHBWeapon Verbose`를 입력한다. 장착 로그는 시작하자마자 나온다.

탄도를 보려면 `HBWeapon`의 `Draw Debug Traces`를 켠다. 파란선은 카메라 조준, 빨간선은 총구에서 나간 총알이다. **커밋 전에 끈다.**

### 장착

- [ ] 로그에 `AttachEquippedWeapon: ... attached to 'WeaponSocket_R'`가 두 번(캐릭터마다 한 번) 나온다.
- [ ] `Socket ... was not found` 경고가 없다.

무기 메시가 아직 없어 손에 아무것도 보이지 않는 것이 정상이다. `Weapon mesh is not assigned yet.` 로그도 정상이다.

### 사격 (호스트, 클라이언트 각각)

- [ ] 왼쪽 버튼을 누르고 있으면 연사되고, 떼면 멈춘다.
- [ ] 쏘는 사람과 상대 화면 양쪽에서 사격 동작이 보인다.
- [ ] 반동으로 시점이 올라가고, 멈추면 되돌아온다. 쏜 사람 화면만 움직인다.
- [ ] 연사하면서 마우스를 아래로 내려 반동을 누르면, 멈춘 뒤 시점이 더 아래로 내려가지 않는다.
- [ ] 30발을 쏘면 멈춘다. 자동 재장전은 없다.

### 재장전 (호스트, 클라이언트 각각)

- [ ] 몇 발 쏜 뒤 R키를 누르면 양쪽 화면에서 재장전 동작이 보이고, 끝날 때까지(AR 코드 기본값 2.2초) 쏠 수 없다.
- [ ] **클라이언트가 조준 중 R키를 누르면 조준이 풀린다.** (F-3의 남은 확인)
- [ ] 탄창이 가득 찼을 때 조준 중 R키를 누르면 조준이 유지된다.
- [ ] 재장전 동작이 끝나기 전에 잘리거나, 끝난 뒤 멈춰 있지 않다. 어긋나면 몽타주 길이와 `ReloadTime`을 비교한다.

### 지연

- [ ] `NetEmulation.PktLag 100`에서 클라이언트가 사격·재장전해도 위치가 튀지 않는다. 사격 동작은 서버 확인 뒤 나오므로 조금 늦는 것이 정상이다.

### 알고 있는 문제

캐릭터 바로 뒤에 엄폐물이나 팀원이 있으면 발사가 막힐 수 있다. Combat의 조준 트레이스가 카메라 위치에서 시작하기 때문이다 (`HBWeaponComponent.cpp:528`, 디스코드 Combat 4번, 답 없음).

## 5. 마무리

- [ ] `Draw Debug Traces`를 껐다.
- [ ] 커밋할 파일이 `BP_HBPlayerCharacter`뿐이다 (몽타주를 고쳤으면 `AM_Player_Rifle_Fire`도). 커밋 태그는 `[Asset]`.
- [ ] `git push -u origin feature/Player/weapon`, Develop 대상 PR. 새 PR 템플릿 기준으로 Player 폴더만 고쳤으면 작성자가 바로 머지한다.
- [ ] `Player_3주차_작업_목록.md`의 F-2, F-3, H-3 남은 확인을 갱신한다.
- [ ] G-3, I-6 (총구 방향)은 무기 메시가 들어온 뒤에 한다.
