# Player 파트(Part 2) 4주차 디스코드 요청

작성일: 2026-12-28 (월) · 담당: Part 2 Player · 받는 사람: Part 1 Core

아래 블록 안의 내용을 그대로 복사해 보낸다.

| 받는 사람 | # | 내용 | 종류 | 필요한 때 | 관련 작업 |
|---|---|---|---|---|---|
| Core | 1 | `LifeState`가 바뀌면 바로 복제 | 요청 | 상호작용 키 연결 때 (12/29) | 4주차 C-3 |

보낸 날: (아직 보내지 않음)

## Core 메시지

````
[Player → Core] LifeState 복제 시점 관련 요청드립니다

**문제**
클라이언트가 다운·소생을 최대 약 1초 늦게 알게 됩니다. 2인 PIE 로그에서 서버와 클라이언트의 "생존 상태" 로그 시각을 비교했습니다. (지연 설정 없음)
- 다운: 0.23초, 0.66초, 0.02초 늦음
- 소생 완료: 0.97초, 0.03초, 0.01초 늦음

**원인**
APlayerState는 엔진 기본값이 초당 1회 복제입니다. (PlayerState.cpp의 SetNetUpdateFrequency(1)) 그래서 바뀐 순간에 따라 0~1초 늦어집니다.

**영향**
- 소생: CanInteract()가 LifeState를 봅니다. 클라이언트에서는 동료가 쓰러진 뒤에도 잠깐 소생 대상으로 잡히지 않습니다.
- UI: OnLifeStateChanged로 표시하는 파티 상태도 같은 만큼 늦습니다.

**제안**
AHBPlayerState::SetLifeState()에서 값을 바꾼 뒤 ForceNetUpdate()를 부르면 어떨까요?
```cpp
BleedOutEndServerTime = NewBleedOutEndServerTime;
LifeState = NewState;
ForceNetUpdate();   // 추가: 다음 복제 주기를 기다리지 않고 바로 보낸다
OnRep_LifeState();
```
다운·소생·사망 때만 불리므로 복제 횟수는 거의 늘지 않습니다. 복제 주기 자체를 올리는 것보다 이쪽이 나아 보입니다.
준비 표시도 늦게 보이면 SetIsReady()에 똑같이 넣으시면 됩니다.

→ 직접 넣으실지, 제가 PR을 올리고 리뷰해 주실지 알려 주세요.
````

## 답변 기록

| 받는 사람 | # | 답변 | 받은 날 |
|---|---|---|---|
| Core | 1 | | |
