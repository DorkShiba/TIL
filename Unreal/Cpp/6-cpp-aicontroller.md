- 최초작성: 26. 10. 9.
- 최종수정: 26. 10. 18.
- 에디터버전: 5.8.2

## 서론
몬스터를 위한 캐릭터 클래스를 작성하였으니 이젠 몬스터가 플레이어에게 다가오게 하는 AI 컨트롤러를 만들고자 한다.

현재는 BP_BasicMonster에 메쉬가 없기 때문에 플레이어 캐릭터가 쓰는 SKM_Quinn_Simple 대신에 SKM_Manny_Simple을 스켈레탈 메쉬로 등록해주었다.
애님 클래스는 플레이어와 동일하게 VS_PlayerAnim으로 해주었다.

## 캐릭터 배치
#### 플레이어 배치
플레이어와 몬스터 캐릭터를 모두 만들어주었으므로 이들을 레벨에 배치해주었다.

![플레이어 스타트 배치](../images/cpp-aicontroller-1.png)
플레이어는 액터 퀵슬롯에서 PlayerStart를 사용하여 배치해주었다.
위 사진처럼 캡슐형으로 확인이 되며, 빨간색 화살표로 표시된 x축에 겹쳐진 하늘색의 작은 화살표가 플레이어 스폰 시 플레이어 캐릭터가 바라보는 방향이다.
180도 돌려서 x축 반대방향으로 돌려줌으로써 시작 시 캐릭터가 카메라쪽을 바라보게 하였다.
![게임 시작 시](../images/cpp-aicontroller-2.png)

#### 카메라 위치/각도 조정
이전 사진을 보면 카메라의 높이가 너무 낮아 시야가 너무 좁다. 카메라의 위치나 각도를 조정하기 위해선 사용 중인 블루프린트 캐릭터에서 카메라를 조정해야 한다.
플레이어 캐릭터인 BP_TopDownCharacter에 들어가면 Camera Boom이란 컴포넌트가 있다. 정확히는 Spring Arm Component로, 자신의 자식 컴포넌트가 자신의 부모로부터 일정 거리, 각도를 유지하게 하는 컴포넌트다.
충돌처리도 가능하기 때문에, 카메라 동작에 사용하여 이동하다가 벽에 가로막히면 자동으로 카메라를 가까이 당기는 등의 로직을 구현할 수 있다.
![카메라 붐](../images/cpp-aicontroller-3.png)

Camera Boom은 자식으로 탑다운 카메라를 두어 카메라가 캐릭터로부터 일정 거리를 유지하게 하는 컴포넌트인 것이다.

![디테일](../images/cpp-aicontroller-4.png)
디테일 탭을 보면 Camera 패널이 있는데 여기의 Target Arm Length를 조절하여 캐릭터와의 거리를 조절할 수 있다. 1600으로 늘려주었다.

#### 몬스터 AI 컨트롤러 생성
몬스터의 동작을 담당하는 AI 컨트롤러를 만들어주었다.
C++ 폴더에서 aicontroller 클래스를 상속하여 DefaultMonsterAI란 이름으로 만들어주었다.

![헤더파일](../images/cpp-aicontroller-5.png)
헤더파일엔 생성자와 틱 이벤트만 먼저 정의해주고 스크립트를 작성하였다.

![스크립트](../images/cpp-aicontroller-6.png)
생성자에서는 틱 이벤트를 사용하기 위해 활성화를 해주었다.
틱 이벤트에서는 플레이어 컨트롤러를 이용해 플레이어 캐릭터와 나(몬스터)의 무브먼트 컴포넌트를 이용하여 방향 벡터를 생성해 간단한 이동로직을 작성하였다.
싱글플레이 게임이므로 GetFirstPlayerController 함수를 사용하였다.

![컨트롤러 등록](../images/cpp-aicontroller-7.png)
만든 ai 컨트롤러를 사용 중인 몬스터인 BP_BasicMonster에 등록한다.
디테일 탭의 Pawn 패널에서 AI Controller Class에 방금 만든 DefaultMonsterAI를 등록해주었다.

## 테스트
레벨에 BP_BasicMonster를 몇 개 배치한 후 테스트 플레이를 해보니 몬스터들이 잘 따라오는 것을 볼 수 있었다.
![테스트](../images/cpp-aicontroller-8.gif)

테스트 영상을 보면 몬스터들이 캐릭터를 바라보지 않고 이상한 방향을 바라보고 있다.

#### 몬스터 수정
BP_BasicMonster에서 풀 블루프린트 에디터를 사용하여 문제를 고쳐주었다.
![풀 에디터](../images/cpp-aicontroller-9.png)
![풀 에디터 2](../images/cpp-aicontroller-10.png)
언리얼 블루프린트 수업에서 블루프린트를 다룰 때 보던 에디터 창이 나타났다.

![뷰포트](../images/cpp-aicontroller-11.png)
뷰포트로 가서 보니 메쉬가 캡슐보다 살짝 위로 떠 있는데다 방향도 캡슐방향과 맞지 않았다.
그래서 아래로 살짝 내려주고 회전시켜서 캡슐과 맞춰주었다.
![수정 후](../images/cpp-aicontroller-12.png)

또한 몬스터의 속도가 빠르다고 판단해 캐릭터 무브먼트 컴포넌트에서 최대 걷기 속도를 300으로 설정하였다.

![테스트 2](../images/cpp-aicontroller-13.gif)
몬스터들이 제대로 플레이어를 바라보며 느린 속도로 다가오는 것을 볼 수 있다.

## 장애물 돌아서 가기
현재 몬스터 AI는 몬스터와 플레이어 사이에 장애물이 있더라도 장애물로 돌진하도록 동작한다. 따라서, 장애물이 앞에 있으면 우회해서 플레이어에게 접근하도록 수정하고자 한다.

DefaultMonsterAI와 같은 AIController는 기본적으로 AI 요소를 구성요소로 갖고 있다. MoveTo- 함수로 이를 사용할 수 있는데, MoveToActor는 대상이 되는 액터로, MoveToLocation은 대상이 되는 지점으로 이동하는 함수이다.
```C++
EPathFollowingRequestResult::Type MoveToActor(AActor* Goal, float AcceptanceRadius = -1, bool bStopOnOverlap = true,
		bool bUsePathfinding = true, bool bCanStrafe = true,
		TSubclassOf<UNavigationQueryFilter> FilterClass = {}, bool bAllowPartialPath = true);
```
파라미터
- AcceptanceRadius: 충분히 접근했다고 판단되는 반경
- bStopOnOverlap: 겹치면 정지할 것인지
- bUsePathfinding: 접근할 때 내비게이션 경로 정보를 사용할 것인지
- bCanStrafe: bAllowStrafe 플래그를 켤 것인지
  - bAllowStrafe는 이동 도중 Strafe(사전상 폭격이란 뜻)를 가능케 할 것인지 나타내는 플래그인데 어떤 의미인지는 잘 모르겠다.
- FilterClass: 경로 찾기를 할 때 사용할 내비게이션 클래스를 위한 필터
- bAllowPartialPath: 목표에 다가갈 수 없을 때 불완전한 경로라도 사용할 것인지

여기서는 기존의 무브먼트컴포넌트를 사용한 이동 로직을 주석처리하고, 일단 목표 액터만 target으로 지정해주었다.

빌드 후 실행하면 몬스터들이 움직이지 않는 것을 볼 수 있다.

이는 내비게이션이 활성화되지 않았기 때문으로, 액터 퀵슬롯에서 Volumes > Nav Mesh Bounds Volume으로 활성화가 가능하다.
정확히는 해당 볼륨 내의 영역에서 내비게이션이 사용가능한 상태가 되는 것이다.
![볼륨 설정](../images/cpp-aicontroller-14.png)

위와 같이 볼륨을 설정해주고 실행한 결과
![테스트 결과](../images/cpp-aicontroller-15.gif)
몬스터들이 큐브를 피해서 접근해오는 모습을 볼 수 있었다.

## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 17강 다가오는 AI 컨트롤러 제작하기](https://www.ddazua.com/course/view.php?id=3539)
- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 18강 실시간으로 액터 생성하기](https://www.ddazua.com/course/view.php?id=3539)