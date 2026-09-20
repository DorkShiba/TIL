- 최초작성: 26. 9. 20.
- 최종수정: 26. 9. 20.
- 에디터버전: 5.8.2

#### 다시하기
가위바위보 후 비겼을 때는 다시 승부를 내야한다.
여러 방법이 있지만, 비겼을 때 그냥 레벨을 리셋하는 방식으로 구현해보았다.

방법은 간단한데, 유저 입력을 받을 시, 결과에 따라 브랜치를 형성한 다음, 비겼을 경우엔 Open Level(By Name) 노드를 사용해 레벨을 다시 열도록 하였고, 레벨 블루프린트에서 로직을 실행하게 하였다.
![다시하기 구현](../images/blueprint-projectRPS-open-level.png)

Open Level (By Name) 함수는 말 그대로 레벨 이름을 Text 자료형으로 입력받아 이름이 같은 레벨을 여는 함수이다. 여기서는 메인 레벨인 RPS를 인자로 넣어주었다.

앞에 3초의 딜레이를 주어 결과 산정 후 결과 연출을 잠시 보여준 후 다시하기를 진행한다.

## 실습 Win, Fail 이후 처리 > 그만하기, 다시하기
이겼을 때와 졌을 때는 새로운 위젯을 띄워 그만할지 다시할지를 유저에게 선택하도록 하였다.
새로운 위젯의 이름은 WBP_Result로 하였으며, 그만하기 버튼과 다시하기 버튼을 아래에 놓아 유저의 입력을 기다린다.

#### 계층구조
WBP_Result가 띄워지면 WBP_Main의 버튼인 가위, 바위, 보 버튼은 눌리지 않아야 한다. 이전 문서의 방식처럼 하나의 큰 버튼을 배경에 깔아 깊이상 뒤에 있는 WBP_Main의 버튼이 눌리지 않게 하는 방식을 택했다.

하지만, WBP_Result의 그만하기 버튼과 다시하기 버튼은 입력을 정상적으로 받아야 하므로
```Text
Canvas Panel
    ├ Button_Dimmed     // WBP_Main의 입력을 가리는 용도의 더미 버튼
    ├ Button_Quit       // 그만하기 버튼
    │   └ Text_Quit
    ├ Button_Restart    // 다시하기 버튼
    │   └ Text_Restart
    └ TextBlock_Result  // 상단에 결과를 나타내주는 텍스트
```
가 된다.

Button_Quit, Button_Restart는 입력을 받아 로직을 실행하므로 IsVariable을 체크해주고, TextBlock_Result의 경우도 결과에 따라 Win과 Fail로 내용이 바뀌므로 IsVariable을 체크한다.

#### 버튼 로직
![버튼 로직](../images/blueprint-projectRPS-button-logic.png)
Button_Quit 클릭 시 Quit Game 함수로 즉시 게임 종료
Button_Restart 클릭 시 레벨 블루프린트에서 비겼을 때 레벨을 새로 열었던 것처럼 Open Level (By Name) 함수로 레벨을 새로 열게 하였다.

#### 텍스트 변경
![텍스트 변경](../images/blueprint-projectRPS-wbp_result-text.png)
커스텀 이벤트에 결과 열거형을 입력으로 받아 해당 열거형 이름 자체를 텍스트로 하도록 하였다.
텍스트 내용 변경은 Set Text 함수로 할 수 있었다.

결과화면:
![이긴 경우](../images/blueprint-projectRPS-wbp_result-win.png)
이긴 경우

![진 경우](../images/blueprint-projectRPS-wbp_result-fail.png)
진 경우

#### To Text
위의 텍스트 변경 파트에서 열거형인 result를 Set Text 함수의 인자로 넣을 때 To Text라는 형변환 함수를 사용하였는데,
![To Text](../images/blueprint-projectRPS-wbp_result-to-text.png)
To Text를 검색했을 때 두개의 결과가 나왔다.

왼쪽의 두 노드에서 위의 To Text가 오른쪽 검색창의 To Text 노드이고, 아래의 이름없는 노드가 검색창의 To Text (Byte) 노드이다.

확인 결과 To Text 함수는 열거형의 이름을 텍스트 자료형의 문자열로 변환하는 함수이고,
To Text (Byte) 함수는 바이트라고 적혀있던 것처럼 열거형 변수를 바이트 자료형의 정수로 변환하는 함수이다. 열거형은 내부적으로 정의 순서에 따라 정수형 상수로 관리되므로 내부의 상수를 끄집어 내는 것이다.

#### 종료
이번 문서로 RPS 프로젝트 진행을 종료하게 되었다.


## 참고자료
- [한창민 언리얼 에디터 강의 - 23 RPS04 결과처리](https://youtu.be/zwPOvE7-gts)
- [한창민 언리얼 에디터 강의 - 24 RPS05 실습 정답](https://youtu.be/H5BJiglBaIc)