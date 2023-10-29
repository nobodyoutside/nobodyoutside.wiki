# Event Dispatchers 및 Delegates 퀵 스타트 가이드 (블루프린트)

[문서](https://docs.unrealengine.com/5.1/en-US/event-dispatchers-and-delegates-quick-start-guide-in-unreal-engine/)

## OnBossDied 이벤트 만들기

### 1 BP_BossDied 생성

1. 액터클래스(Actorclass)를 상속 받아 생성
   1. ![BP_BossDied](Event%20Dispatchers%20및%20Delegates%20퀵%20스타트%20가이드/2023-06-16-00-06-09.png)
2. 콜리전(BoxCollision) Compoent 추가
3. 콜리전 숨김처리(Hidden in Game)
4. 콜리전에 'Add OnCompenentBeginOverlap' 이벤트 추가(AddEvent)
   1. 'On Component Begin Ovralp(Box)' 생성
5. 이벤트 디스패처에서  OnBossDied 이름으로 생성 하여 이벤트에서 연결

### 2 BP_BossDoor 생성

1. 액터 생성
2. 스태틱 메쉬 생성
3. 커스텀 이벤트 생성(OpenDoor)
4. 이벤트에서 타임라인 생성
   1. 타임라인 노드 추가![타임라인 노드 추가 메뉴](Event%20Dispatchers%20및%20Delegates%20퀵%20스타트%20가이드/2023-06-16-00-18-33.png)
5. 타일라인에 트랙 추가![타임라인에서 트랙 추가 메뉴](Event%20Dispatchers%20및%20Delegates%20퀵%20스타트%20가이드/2023-06-16-00-16-15.png)