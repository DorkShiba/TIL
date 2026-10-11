- 최초작성: 26. 10. 4.
- 최종수정: 26. 10. 11.
- 에디터버전: 5.8.2

## 서론
한창민 강사의 언리얼 블루프린트 강의에서 진행하는 연습 프로젝트, NRBP(Number Run by BluePrint)에 관한 문서이다.

유저의 입력없이 숫자가 달리는 게임이며, 게임 '우마무스메'를 모티프로 하였다.

이번 문서에서는 숫자들의 달리기 도착처리를 진행하였다.
도착 후 모든 숫자들을 멈추게 한 후, 승리와 패배 모션을 간단히 연출하였다.

#### 도착처리
레벨에 TriggerBox를 설치하고 레벨 블루프린트에서 해당 트리거박스의 On Actor Begin Overlap 이벤트로 도착을 처리하도록 하였다.
기존에 레벨 블루프린트에서 모든 숫자들을 담은 배열 BP_NumberArray가 있기 때문에 for each 루프를 통해 모든 숫자들을 멈춰주었다.
![숫자 멈추기](../images/blueprint-projectNRBP-1.png)

for each 루프 앞에 있는 Cast To BP_Number 노드는 말 그대로 인자로 받은 객체를 BP_Number 타입으로 변환하는 노드이다.
On Actor Begin Overlap에서 출력하는 두개의 오브젝트 레퍼런스로 Overlapped Actor와 Other Actor가 있는데, 여기서 오버랩 액터는 저 이벤트를 발생시킨 액터(여기선 도착지점 트리거박스)를 의미하고, 아더 액터는 트리거 액터에 충돌한 액터를 의미한다.

#### 승패연출
1등으로 도착한 숫자는 승리 연출을, 그 외 숫자들은 패배 연출을 하도록 간단한 연출들을 구현하였다.

먼저 승리연출은, 그 자리에서 z축 방향으로 500만큼 올라온 후 z축회전(Yaw)
패배 연출은 그 자리에서 y축 음의 방향으로 눕기(Pitch)

BP_Number에 CE_SetResult라는 커스텀 이벤트를 만들고 불리안 타입으로 IsWin이란 인자를 받게 하였다.
그 후 승리한 경우엔 그 위치에서 z축 좌표만 500을 올리고 상태를 WIN으로 바꾸며, 패배한 경우엔 Pitch를 -50으로 하고 상태를 FAIL로 바꾼다.
![승패 이벤트](../images/blueprint-projectNRBP-2.png)

패배한 경우에는 눕기만 하고 끝이지만, 승리한 경우에는 지속적으로 z축 회전을 해줘야 하는데, 이는 Event Tick에서 진행해야 한다.
![승리 연출](../images/blueprint-projectNRBP-3.png)

## GUI
위젯 블루프린트를 이용해 타이틀 화면과 숫자 선택 화면, 그리고 인게임에서 내가 선택한 숫자와 현재 1등인 숫자를 보여주는 UI를 간단히 만들었다.

#### 타이틀 UI
WBP_Title이란 이름으로 위젯 블루프린트를 만든 다음, 이전 프로젝트인 Project RPS와 같이 배경 이미지 -> 배경 블러 -> 작은 배경 이미지 순으로 배치하였다.
그 다음, 배경 이미지의 버튼 위치에 버튼 UI를 배치한 다음 투명하게 설정하였다.
![UI 전체 모습](../images/blueprint-projectNRBP-4.png)

버튼의 동작은 이벤트 디스패쳐로 구현하였으며, 그 이름은 ED_ClickStart이다.

#### 숫자 선택 UI
타이틀 화면에서 시작 버튼을 누르면 숫자 선택화면으로 넘어간다. WBP_Select란 이름으로 위젯 블루프린트를 생성한 다음, WBP_Title과 같은 방식으로 배경 이미지를 배치하였다.
그 다음엔 숫자 선택 버튼에 버튼을 각각 배치하였으며, 해당 버튼들의 동작 또한 ED_ClickNumber란 이벤트 디스패쳐로 구현하였다. 이 디스패쳐는 인티저형의 Number를 입력으로 받는다.
![UI 전체 모습](../images/blueprint-projectNRBP-5.png)
![이벤트 디스패쳐](../images/blueprint-projectNRBP-6.png)

#### 인게임 HUI
숫자를 선택하고 나면 게임이 시작된다.
인게임 화면에선 왼쪽 위에 내가 선택한 숫자가, 오른쪽 위에는 현재 1등으로 달리고 있는 숫자가 나타난다.
이름은 WBP_HUD로 설정하였다.

액자 이미지와 숫자 이미지, 텍스트 박스를 적절히 배치해주었으며, 숫자 이미지는 유저 선택과 현재 1등이 누군지에 따라 달라지므로 코드로 설정해 주어야 한다. 따라서, IsVariable을 체크해주었다.
![UI 전체 모습](../images/blueprint-projectNRBP-7.png)

그리고 이미지의 경우, CE_Win과 CE_SelectNumber란 이벤트를 만들어서 인티저를 입력으로 받아 해당하는 숫자 이미지로 변환하는 로직을 구성했다.
![이미지 로직](../images/blueprint-projectNRBP-8.png)
Textures 배열에는 숫자 이미지 4개를 미리 저장해 주었다.

## 레벨 블루프린트
레벨 블루프린트에선 가장 먼저 4개의 BP_Number들을 배열에 미리 저장한 후, WBP_Title을 생성해 ED_ClickStart에 CE_OnClickStart 이벤트를 바인딩한다.

해당 이벤트는 WBP_Select를 생성한 다음 ED_ClickNumber에 CE_OnClickNumber 이벤트를 바인딩 한 후, WBP_Title을 삭제하는 동작을 수행한다.
![CE_OnClickStart](../images/blueprint-projectNRBP-9.png)

CE_OnClickNumber는 WBP_HUD를 생성하고 WBP_Select를 삭제한 다음, 입력받은 인티저를 그대로 WBP_Select의 이벤트인 CE_Win과 CE_SelectNumber로 넘겨 WBP_HUD의 두 이미지가 나타내는 숫자가 모두 플레이어가 선택한 숫자가 되게 한다.
![CE_OnClickNumber](../images/blueprint-projectNRBP-10.png)

이 다음엔 약간의 딜레이를 준 후 달리기를 시작한다.

#### 랭킹 알고리즘
WBP_HUD의 오른쪽 위 이미지가 현재 1등을 달리는 숫자의 이미지가 되려면 런타임 중에 현재 누가 1등인지를 알아내야 한다. 이를 위해 간단한 랭킹 알고리즘을 사용한다.
```Text
입력
arr -> 순위를 매기고자 하는 항목들의 배열

rank -> arr와 길이가 같은 올 제로 배열
for i = 1 ... n-1 do
    count -> 0
    for j = 1 ... n-1 do
        if (i != j) and (arr[i] < arr[j]) do
            count -> count + 1
    rank[i] -> count

arr[i] < arr[j]는 arr에 저장된 값이 더 높은 것이 더 높은 순위를 가진다는 가정 하에 제시한 비교자로, 순위선정 기준에 따라 비교자는 달라짐
```
MergeSort를 활용해서 더 효율적으로 돌릴 수도 있지만, 일단은 O(n^2)의 단순한 알고리즘을 사용했다.
현재 순위선정 기준은 '얼마나 멀리 달렸는가'이다. Y축 양의 방향으로 달리므로 Y좌표가 큰 숫자가 높은 순위를 갖게 비교자를 설정한다.

![초기화 후 이중반복문](../images/blueprint-projectNRBP-11.png)
초기화 후 이중반복문 시작까지이다.
레벨블루프린트 맨 처음에 4개의 BP_Number를 저장한 BP_NumberArray를 그대로 사용하였고, 랭크배열이 올 제로로 초기화되므로 굳이 중간에 count 변수를 쓰진 않았다.

![이중반복문 내부](../images/blueprint-projectNRBP-12.png)
이중반복문 내부
SetRank란 함수로 묶은 다음, Event Tick에서 매 틱마다 실행하도록 하였다.

![이벤트 틱](../images/blueprint-projectNRBP-13.png)
Event Tick의 동작이다.
HUI가 있을 때만 숫자 이미지를 띄워야 하므로 검증 WBP_HUI 검증 게터를 사용해 WBP_HUI가 있을 때만 랭킹 알고리즘을 실행하게 하였다.
랭크배열을 돌아 그 값이 0인 인덱스를 찾는다. 랭킹값이 0이란 것은 자신보다 높은 순위의 항목이 0개라는 의미이므로 1위를 의미한다.

## 카메라 로직
현재는 플레이하면 카메라가 숫자들을 따라가지 못해 나중에는 달리는 숫자가 보이지 않는다.
현재는 플레이어 컨트롤러의 기본 카메라를 쓰고 있어 이를 제어할 로직이 없기 때문에 카메라를 하나 새로 배치하여 이를 제어하는 로직을 추가하였다.

#### 카메라 배치 및 연출
액터 퀵슬롯에서 카메라 액터를 가져와 달리기 시작지점에 배치하였다.
그리고 플레이어 스타트를 종점에 배치해 이후에 있을 게임 시작 시의 간단한 카메라 연출을 준비하였다.

![카메라 액터 위치](../images/blueprint-projectNRBP-14.png)
카메라 액터 위치

![플레이어 스타트 위치](../images/blueprint-projectNRBP-15.png)
플레이어 스타트 위치

![카메라 블렌드](../images/blueprint-projectNRBP-16.png)
달리기 시작 후에 2초 동안 카메라를 블렌드시켰다.
블렌드 타깃인 cameraRef는 아까 추가한 카메라 액터이며, 이를 통해 플레이어 스타트 -> 카메라 액터로 블렌딩 무브가 이루어져 간단한 카메라 연출이 완성되었다.

![연출 장면](../images/blueprint-projectNRBP-17.gif)

#### 1등 따라가기
이벤트 틱 노드에서 랭킹 알고리즘으로 1등을 알아내 WBP_HUD에 띄우는데, 이때 알아낸 1등 숫자의 Y 좌표를 그대로 가져와 카메라 액터에도 적용하도록 하였다.

![1등 따라가기](../images/blueprint-projectNRBP-22.png)

#### 결과 WBP
달리기 결과를 보여주는 위젯인 WBP_Result를 만들어서 결과 연출을 진행하였다.
달리기가 끝났을 때, BP_Number들의 로테이션으로 3초간 결과 연출을 진행한 후, WBP_Result로 1, 2, 3등 숫자를 화면에 띄워 마무리하였다.

![결과 위젯 생성](../images/blueprint-projectNRBP-18.png)
3초 후 결과 위젯 생성 및 결과 연출 이벤트 호출

![결과 위젯 모습](../images/blueprint-projectNRBP-19.png)
![결과 연출 로직](../images/blueprint-projectNRBP-20.png)
레벨 블루프린트에서 만든 랭크 배열을 가져와 1, 2, 3등에 해당하는 인덱스를 알아내 이미지를 설정한다.

![완성된 결과 연출](../images/blueprint-projectNRBP-21.gif)


## 참고자료
- [한창민 언리얼 에디터 강의 - 27 NRBP02 충돌처리](https://www.youtube.com/watch?v=DX1jOOcI_VM)
- [한창민 언리얼 에디터 강의 - 28 NRBP03 도착 연출](https://youtu.be/erzqJK-oQZs)
- [한창민 언리얼 에디터 강의 - 29 UMG 01](https://www.youtube.com/watch?v=XJefhaK1YqM)
- [한창민 언리얼 에디터 강의 - 29 UMG 02](https://youtu.be/b93i4bjU3MI)
- [한창민 언리얼 에디터 강의 - 30 UMG 03](https://youtu.be/_-8rT6IShBg)
- [한창민 언리얼 에디터 강의 - 31 Camera](https://youtu.be/xXnv1Dc51-I)