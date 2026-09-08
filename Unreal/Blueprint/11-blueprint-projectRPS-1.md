- 최초작성: 26. 9. 6.
- 최종수정: 26. 9. 8.
- 에디터버전: 5.8.2

## 서론
GUI 위젯을 생성하고 배치, 사용하는 법을 배웠다. 위젯만을 사용하여 간단한 가위바위보 게임을 만들어보자.
[프로젝트](https://github.com/DorkShiba/RPS)

#### 레벨 준비
액터를 사용하지 않고 위젯만을 사용할 것이기 때문에 완전히 빈 레벨을 만들어준다.

## 메인 위젯: WBP_Main
![hierarchy](../images/blueprint-projectRPS-wbp_main-hierarchy.png)
![designer](../images/blueprint-projectRPS-wbp_main-designer.png)
맨 뒤의 가장 큰 이미지가 Background, 그 이미지를 흐리게 만드는 요소가 Background Blur, 배경 이미지와 똑같으면서 크기가 작은 중앙의 이미지가 Image_Back, Image_Back의 중앙에 손 모양의 이미지가 image_PC이다.

#### Background Blur
Special Effect > Background Blur를 선택하거나 팔레트 검색창에 검색하여 배치 가능하다.

Details 탭의 Appearance의 Blur Strength를 조절하여 흐림 정도를 조절 가능하다.

Z-Order가 자신보다 낮은 요소들 중 화면에 렌더링 되는 것들을 모두 블러처리 하며, Z-Order가 같은 경우, 하이어라키 기준으로 백그라운드 블러보다 위에 있는 것들만 블러처리된다.

#### Image_Back
Appearance의 Brush에서 Image를 선택하여 원하는 이미지로 변환 가능하다.

이미지 사이즈를 임의로 조절할 수도 있지만, Slot(Canvas Panel Slot)의 Size To Content를 체크하면 실제 이미지크기로 자동 설정된다.

#### image_PC
PC가 선택한 패를 나타내는 이미지이다. PC가 무엇을 선택했는지에 따라 이미지를 달리해주어야 하므로 그래프 창에서 로직을 추가해준다. 디테일 탭 맨 위의 Is Variable을 체크해주어야 코드로 제어 가능해진다.

image_PC의 이미지를 변환하는 방법을 디자이너 창에서 보면 brush를 조작하는 것을 알 수 있다. 이는 그래프 창에서 코드로 조작할 때도 마찬가지다. Set Brush from Texture를 사용해 원하는 텍스처로 이미지 변환이 가능하다.

![image_PC 로직](../images/blueprint-projectRPS-image_PC-logic.png)
텍스쳐를 크기 3의 배열로 관리하였다.

#### 레벨블루프린트
![레벨블루프린트](../images/blueprint-projectRPS-level-blueprint.png)
Random Integer in Range를 이용해 0~2의 랜덤 정수를 생성하고, 이를 인덱스로 해서 image_PC의 이미지를 변환한다.

## 간단한 이미지 리터칭
컨텐츠 브라우저에서 이미지를 더블클릭하면 이미지 편집창이 나타난다.
Details 탭의 Adjustments에서 Brightness를 조절하면 밝기를, Brightness Curve를 조절하면 밝기 커브, 즉 대비를 조절할 수 있다.


## 참고자료
- [한창민 언리얼 에디터 강의 - 18 RPS01](https://www.youtube.com/watch?v=N7s_ET6YIuM)
- [한창민 언리얼 에디터 강의 - 19 RPS02 Image PC 제어하기](https://www.youtube.com/watch?v=bbQlcNjPLKg)