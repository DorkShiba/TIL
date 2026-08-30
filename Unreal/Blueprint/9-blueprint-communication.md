- 최초작성: 26. 8. 30.
- 최종수정: 26. 8. 30.
- 에디터버전: 5.8.2

## 통신
블루프린트에서 통신은 크게 3가지 종류가 있다

- LevelBlueprint -> BlueprintClass
- BlueprintClass <-> BlueprintClass
- BlueprintClass -> LevelBlueprint

#### 레벨블루프린트 -> 블루프린트클래스 통신
이전 클래스 시간에 만든 BP_Cube를 이용해 간단한 통신 구현
레벨에 배치된 BP_Cube가 오른쪽으로 이동하다가 y좌표 500 이상일 때 멈추게 해보자.

- BP_Cube 레퍼런스 준비
![Reference Prepare](../images/blueprint-communication-refprep.png)
- BP_Cube 클래스에 통신을 위한 이벤트 준비
![Class Event](../images/blueprint-communication-event.png)
  - 우클릭 후 Add Custom Event를 클릭하여 사용자 정의 이벤트 추가 가능
- 조건판별 후 이벤트 발동
![Event Trigger](../images/blueprint-communication-event-trigger.png)
  - BP_CubeRef 변수의 게터를 우클릭 하면 Convert to Validated Get이 있는데 이는 IsValid 체크가 포함된 게터로 변환하는 기능이다

#### 블루프린트클래스 간의 통신
레벨에 BP_Cube와 반대방향으로 가는 인스턴스(BP_Cube2)와 살짝 뒤에서 따라오는 BP_Cube3를 추가로 배치

BP_Cube가 멈출 때 나머지 두 큐브는 반대 방향으로 이동하게 해보자.

- BP_Cube 클래스 내에 다른 BP_Cube 인스턴스의 레퍼런스 준비: 변수 인스턴스 기능 이용
![Instance Reference](../images/blueprint-communication-instance-ref.png)
  - 변수 타입 지정 시 BP_Cube를 검색하고 나온 결과에 우클릭을 하여 Object Reference를 선택해야 한다.
  - 이 배열을 퍼블릭으로 지정한 후 에디터에서 직접 추가한다.
- 커스텀 이벤트 추가
![커스텀 이벤트](../images/blueprint-communication-event2.png)
- 조건판별 후 트리거
![이벤트 트리거](../images/blueprint-communication-event-trigger2.png)

#### 실습 1
BP_Patrol이 2번 turn할 때 모든 BP_Cube를 멈추게 하자

![답안](../images/blueprint-communication-prac-ans.png)
- turn 횟수를 저장할 turnNum 변수
- 레벨에 있는 모든 BP_Cube들을 저장하는 배열 선언
  - 퍼블릭으로 설정해서 에디터에서 추가하면 편리

#### 블루프린트클래스 -> 레벨블루프린트 통신
레벨에 BP_Patrol을 배치하자.
BP_Patrol이 4번 턴하면 모든 BP_Cube를 다시 움직이게 해보자.

함수 호출에는 Pull과 Push가 있다.

##### Pull: 일반적인 호출방식
- 정보가 필요한 객체가 정보를 가진 객체를 호출함
- 호출해 받은 정보를 처리한다.
- 정보가 필요한 객체가 호출 시점을 정의한다.

- 장점
  - 흐름이 직관적이다.
  - 호출 시점을 요청자가 정확히 정의한다.
- 단점
  - 체력변경이나 몬스터 처치 등 정보 처리 시점이 불규칙적인 경우 계속 확인하기 위해 Tick이나 Timer를 사용해야 한다.
  - 요청 객체가 상대 객체를 알아야 한다.
  - 커플링(상호참조) 문제가 있다.

##### Push
- 이벤트 디스패처를 사용해 구현
- 주체가 되는 액터에 필요한 모든 함수를 넣어둔다.

- 장점
  - 커플링이 줄어들고 확장이 쉽다
  - 불필요한 반복확인이 없다
- 단점
  - 바인딩 전에 발생한 이벤트는 처리 불가
  - 호출 흐름이 여러 객체로 퍼지면 디버깅이 어려워진다.


블루프린트 클래스에서 레벨블루프린트로의 통신은 이벤트 디스패처를 이용한 Push 방식의 함수를 사용하면 편리하다.

- 이벤트 디스패처 생성 후 호출
![New Event dispatcher](../images/blueprint-communication-event-dispatcher.png)
![Event dispatcher call](../images/blueprint-communication-event-dispatcher-call.png)
  - 4번 turn 했음을 알리는 이벤트 디스패처 생성 후 호출
- 이벤트 바인딩
![Event dispatcher bind](../images/blueprint-communication-event-dispatcher-bind.png)

Pull 방식으로 구현했다면, 레벨블루프린트의 Event Tick으로 BP_Patrol의 턴 횟수를 매번 체크하여 BP_Cube들을 움직이게 할지를 결정했을 것이다.
이러한 방식은 매 틱마다 패트롤의 턴 횟수를 게터 함수 호출로 가져온다는 점에서 오버헤드가 커지게 된다.

하지만 위 사진처럼 Push 방식을 사용하면 레벨블루프린트에선 패트롤의 ED_TurnMax라는 이벤트 디스패처에 함수를 바인딩(구독)만 해놓으면 나중에 패트롤이 일정 턴 횟수가 되었을 때 디스패처를 스스로 호출하기에 정확한 시점에 한번만 함수가 실행되어 오버헤드가 줄어든다.

## 트리거 액터
액터 퀵슬롯에 Trigger를 검색하면 Trigger box, Trigger capsule등의 트리거 액터를 볼 수 있다. 이들은 다른 액터가 자신에게 충돌하면 트리거 이벤트를 발생시킨다.
Add Event for Trigger Box에서 Collision에 있는 이벤트들을 많이 사용한다.

- Add On Actor Begin Overlap: 충돌 시작 시에 발생
- Add On Actor End Overlap: 충돌 끝날 때에 발생

## 실습 2
- 레벨 이름: Level_Demo
- 블루프린트 클래스(BP_Sphere, BP_PIN)
![문제1](../images/blueprint-communication-prac2-prob1.png)
1. 1번 이동 > Trigger통신 
   - TriggerBox 충돌 > TriggerBox 이벤트 처리 > 1번 멈춤
2. 레벨블루프린트 > 블루프린트 클래스 통신
   - 레벨블루프린트 2번(BP_PIN)을 위로 이동
3. 블루프린트 클래스 > 블루프린트 클래스 통신
   - 2번(BP_PIN)이 3번(BP_PIN), 4번(BP_PIN) 좌우로 이동
4.  블루프린트 클래스 > 레벨블루프린트 통신
    - 2번(BP_PIN)이 높이 500이상 올라가면 > 레벨 블루프린트 통신 
5. 레벨블루프린트 > 블루프린트 클래스 통신
   - 레벨블루프린트 1번(BP_Sphere) 이동

![문제2](../images/blueprint-communication-prac2-prob2.gif)

답안
![답안1](../images/blueprint-communication-prac2-ans1.png)
- 레벨블루프린트 BeginPlay: 1번 BP_Sphere와 2번 BP_Pin의 레퍼런스를 저장
- BP_Pin 클래스의 이벤드 디스패처인 MaxZ에 이벤트 바인드
  - 1번 BP_Sphere의 델타 y값을 10으로 설정해 다시 움직이게 함

![답안2](../images/blueprint-communication-prac2-ans2.png)
- Trigger Box의 Begin Overlap 이벤트: 1번 BP_Sphere의 델타 y값을 0으로 설정해 정지시킴
- 그 후 2번 BP_Pin의 이벤트인 TrgBox_Enter를 발동
- 트리거 박스 통신

![답안3](../images/blueprint-communication-prac2-ans3.png)
- BP_Sphere 클래스: 매 틱마다 델타 y값만큼 이동

![답안4](../images/blueprint-communication-prac2-ans4.png)
- BP_Pin 클래스의 TrgBox_Enter 이벤트: 트리거 박스에 충돌 진입 시 레벨블루프린트에서 발동시키는 이벤트
- 델타 z값을 10으로 설정해 위로 이동하게 함, 레벨블루프린트->블루프린트클래스 통신
- Move_delta 이벤트: 플로트 값을 입력받아 델타 값으로 설정
- 트리거 박스 진입 시 2번 BP_Pin이 3, 4번 BP_Pin의 Move_delta 이벤트를 호출하여 좌우 이동하게 함(블루프린트 클래스 간 통신)

![답안5](../images/blueprint-communication-prac2-ans5.png)
- BP_Pin 클래스의 Event Tick: 델타값만큼 이동
- z 좌표가 500이상이면 MaxZ 이벤트 디스패처를 호출해 위의 레벨블루프린트가 바인딩한 이벤트를 실행함(블루프린트클래스 -> 레벨블루프린트 통신)


## 참고자료
- [한창민 언리얼 에디터 강의 - 14 통신1](https://www.youtube.com/watch?v=4OiroSknCs8)
- [한창민 언리얼 에디터 강의 - 15 통신2](https://www.youtube.com/watch?v=I0Vf8Q2xXLw)
- [한창민 언리얼 에디터 강의 - 15 1 통신2 1](https://www.youtube.com/watch?v=6wdKPyKvVXg)
- [한창민 언리얼 에디터 강의 - 16 통신3](https://www.youtube.com/watch?v=27x27g8D8Kk) 