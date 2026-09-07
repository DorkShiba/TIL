- 최초작성: 26. 9. 6.
- 최종수정: 26. 9. 6.
- 에디터버전: 5.8.2

## GUI 생성
컨텐츠 브라우저에서 우클릭 후 User Interface를 클릭하면 여러 메뉴가 있지만 가장 많이 사용되는 GUI는 Widget Blueprint이다. 클릭하면 블루프린트 클래스를 만들 때처럼 부모 클래스를 선택할 수 있는데, 일단은 User Widget을 선택하고 생성하자.

이러힌 위젯 혹은 GUI는 Unreal Motion Graphic(UMG)나 WBP(Widget BluePrint)로 많이 표현한다.

#### WBP 에디터
![WBP 에디터](../images/blueprint-gui-new-widget.png)
새 WBP를 생성해 들어가면 위와 같은 에디터 창이 있다.
(가운데 점선 박스는 Panel을 추가한 모습으로, 첫 생성 시엔 완전히 비어있다)

왼쪽 Palette 목록을 통해 Hierarchy에 위젯 요소들을 추가할 수 있고, 가운데 Designer 창을 통해 마우스로 조작 및 편집할 수 있다.

우측 상단을 보면 Designer와 Graph가 있는데 현재 펼쳐진 창은 Designer로 말 그대로 구성요소들을 배치 및 편집하는 창이며, Graph는 블루프린트 클래스나 레벨 블루프린트의 Event Graph 창과 동일하게 구성요소들의 동작을 코딩하는 창이다.

구성요소들을 하이어라키에 추가할 땐 보통 Panel 탭에 있는 패널류 컴포넌트를 루트로 삼는 경우가 많다. 가장 기본이 되는 건 Canvas Panel이다.

가운데 뷰포트의 우측 상단에 Screen Size를 클릭함으로써 게임의 화면 사이즈를 선택할 수 있다.

#### 구성요소의 배치와 앵커
Common 탭에서 Text를 하나 배치해보았다. 일반적인 레벨에 액터를 배치할 때에 비해 위젯 요소의 배치가 다른 점은 Anchor(앵커)가 존재한다는 점이다.

![앵커](../images/blueprint-gui-anchor.png)
앵커는 캔버스 패널에서 UI가 어디에 위치할 것인가를 결정할 때 기준이 되는 지점이며, 에디터 뷰포트에서 캔버스 패널의 해바라기 모양으로 나타난다.
오른쪽 디테일 탭 슬롯 칸의 Alignment는 UI 컴포넌트의 어느 지점을 배치할 것인가를 의미한다. 현재 (0, 0)으로 되어있는데, 이는 텍스트 블록 UI의 (0, 0) 지점을 앵커를 기준으로 배치한다는 의미이다. 왼쪽 위가 (0, 0)이며, 오른쪽 아래가 (1, 1)이다.
앵커의 가운데에 동그란 점이 있는데, 이 점을 기준으로 Position X만큼 오른쪽으로, Position Y만큼 아래로 이동하는 것이다. X좌표는 오른쪽으로 갈수록 커지며, Y좌표는 아래로 내려갈수록 커진다.

![앵커 프리셋](../images/blueprint-gui-anchor-presets.png)
앵커의 위치는 Anchors 옆의 화살표를 눌러 Min과 Max 값을 직접 조절할 수도 있지만, 리스트 다운해서 프리셋을 이용할 수도 있다.

![앵커 올맥스](../images/blueprint-gui-anchor-allmax.png)
앵커 프리셋 중 오른쪽 아래의 것을 선택하면 위 사진처럼 된다. 맨 처음 앵커 사진과 달리 Position X, Y를 설정하는게 아니라 Offset Left/Right/Top/Bottom을 설정한다. 이는 말 그대로 UI 컴포넌트의 왼/오/위/아래의 패딩 크기를 결정하는 것이다.

#### 버튼
Common 탭에서 Button을 클릭함으로써 버튼을 추가할 수 있다.
버튼의 디테일 탭에서 맨 아래를 보면 Events라는 파트가 있으며 On Clicked, On Pressed 등 버튼의 조작과 관련한 이벤트들을 지정할 수 있지만, 디테일 탭 맨 위의 Is Variable 칸을 체크해야 이벤트들을 사용가능하다.

각 이벤트들을 알아보자면
- On Clicked: 버튼을 눌렀다가 떼는 순간 발동
  - 버튼을 눌렀다가 누른 상태로 벗어난 후 떼면 발동되지 않지만, 버튼을 누른 상태에서 벗어났다가 다시 버튼 위로 돌아와 마우스를 떼면 발동한다.
- On Pressed/Released: 버튼을 누르는/떼는 순간 발동
- On Hovered/Unhovered: 버튼 위에 마우스를 올려놓는/버튼을 벗어나는 순간 발동

클릭 이벤트는 눌렀다가 **떼는** 순간에 발동하지만 프레스 이벤트는 **누르는** 순간 발동한다. 따라서, FPS 게임의 격발처럼 사용자의 반응에 민감해야 하는 경우, 클릭보다는 프레스가 적절할 수 있다.

#### 위젯의 사용
레벨에 위젯을 배치하는 방법은 레벨 블루프린트에서 Create Widget 노드를 사용하는 것이다. 입력 핀의 Class에서 우리가 만든 위젯 WBP_Test를 지정하면 시작 후 우리의 위젯이 생성된다.
그런데 이 '생성'이라는 말이 레벨에 배치한다는 말이 아니다. 인스턴스 정보를 만들어 메모리에 저장하는 것이다. 따라서, Return value를 가져와 Add to Viewport 노드에 연결해 주어야 비로소 위젯이 레벨(정확히는 뷰포트)에 배치되어 우리의 눈에 보이게 된다.

## 실습
가상키보드 만들기
레벨명: SampleControl
사용 클래스 및 위젯: BP_ControlCube, WBP_Control

![위젯 예시](../images/blueprint-gui-prac-ex.png)
가상 키보드를 이용하여 BP_ControlCube를 제어하자.
- <, > 버튼을 눌러 좌우로 계속 이동(누르는 순간 해당 방향으로 계속 이동)
- 0 버튼을 누르면 가운데로 이동

답안
![답안1](../images/blueprint-gui-prac-ans1.png)
BP_ControlCube의 상태를 정의하는 ECubeState 열거형

![답안2](../images/blueprint-gui-prac-ans2.png)
BP_ControlCube 행동로직

![답안3](../images/blueprint-gui-prac-ans3.png)
WBP_Control의 각 버튼별 클릭 시 이벤트 로직

![답안4](../images/blueprint-gui-prac-ans4.png)
SampleControl 레벨 블루프린트 시작 시 위젯을 생성 및 배치 후 위젯의 BP_ControlCube 레퍼런스 변수에 실제 인스턴스 연결


## 참고자료
- [한창민 언리얼 에디터 강의 - 18 UMG01](https://www.youtube.com/watch?v=vxp5yQQlqxg)
- [언리얼 엔진 공식문서 - 앵커](https://dev.epicgames.com/documentation/unreal-engine/umg-anchors-in-unreal-engine-ui?lang=ko)
- [한창민 언리얼 에디터 강의 - 가상키보드](https://www.youtube.com/watch?v=nOFddPftHR8)