- 최초작성: 26. 9. 19.
- 최종수정: 26. 9. 27.
- 에디터버전: 5.8.2

## 서론

현재 사용하는 블루프린트 캐릭터에 기본적으로 적용되어 있는 애니메이션 외에 직접 애님 인스턴스를 만들어 애니메이션을 적용해 보았다.

#### 블루프린트 애니메이션 생성
컨텐츠 브라우저 우클릭 > Animation > Animation Blueprint를 통해 블루프린트 애니메이션을 생성한다.

스켈레톤을 고르는 창이 나오는데, SK_Mannequin이 현재 레벨에서 다루는 플레이어의 마네킹이기 때문에 이를 골라주고 VSPlayerAnim이라는 이름으로 생성하였다.

## 블루프린트 애니메이션
![애니메이션 창](../images/cpp-anim-instance-bp-anim.png)
VSPlayerAnim을 더블클릭하여 애니메이션 창을 열어준다.
머티리얼 편집창과 유사하게 가운데 그래프 창이 있고, 출력 포즈 노드가 있다.

#### 애님 클래스 적용
VSPlayerAnim을 캐릭터에 적용해본다.
지금은 따로 만들어놓은 캐릭터가 없기에 컨텐츠 브라우저에서 TopDown/Blueprints에서 기본제공된 캐릭터인 BP_TopDownCharacter를 사용한다.

![캐릭터](../images/cpp-anim-instance-bp-character.png)
더블클릭하면 위 화면이 나타나는데, 오른쪽 디테일 탭의 Animation에 Anim Class 항목이 기본으로 주어지는 ABP_Unarmed_C 클래스이다.
방금 만든 VSPlayerAnim을 택해주면 등록이 되는데, 이름 뒤에 _C가 붙는다. 클래스를 의미하는 것으로 보인다.

저장 및 컴파일 후 플레이를 하면 움직임은 전과 동일하지만, 애니메이션이 적용되지 않아 가만히 서있는 채로 이동한다.

#### 애니메이션 추가
VSPlayerAnim에 들어가서 오른쪽 아래를 보면 에셋 브라우저가 있다.
![에셋 브라우저](../images/cpp-anim-instance-asset-browser.png)

기본제공 애니메이션 중 서있는 애니메이션으로 MM_Idle을 선택해 가운데 편집창으로 끌어오고, Pose 핀을 연결해주었다.
![핀 연결](../images/cpp-anim-instance-pin.png)

그 후 실행했더니 이젠 MM_Idle 애니메이션이 적용된 상태로 움직이는 모습을 볼 수 있었다.

## 애님 인스턴스 생성
기본제공 캐릭터 및 애니메이션처럼 캐릭터 이동상태에 따라 애니메이션이 바뀌길 원하므로, 직접 포즈 및 애니메이션을 정의하는 코드를 작성하도록 하였다.
C++ 클래스 중 AnimInstance를 상속하는 클래스 VSAnim을 퍼블릭으로 생성하였다.

![초기헤더](../images/cpp-anim-instance-init-anim-header.png)
VSAnim 헤더파일의 초기상태이다.

![헤더 작성](../images/cpp-anim-instance-anim-header-write.png)
작성 후의 헤더파일이다.

![스크립트 작성](../images/cpp-animation-bp-anim-script-edit.png)
cpp 스크립트는 위와 같이 작성하였다.

## 블렌드 스페이스
캐릭터의 이동속도에 따라 가만있기 -> 걷기 -> 달리기 순으로 애니메이션을 변화시키고자 하였다. 우선 캐릭터의 이동속도가 빠른 편이라 이동속도를 조금 줄여주었다.

![이동속도 조정](../images/cpp-animation-walk-speed.png)
현재 사용중인 캐릭터인 TopDown/Blueprint/의 BP_TopDownCharacter의 디테일 탭에서 Character Movement: Walking에서 Max Walk Speed를 기존 600cm/s에서 500으로 줄여주었다.

블렌드 스페이스를 만들기 위해선 적용할 애니메이션 블루프린트의 스켈레톤을 찾아야 한다.
![스켈레톤 찾기](../images/cpp-animation-find-skeleton.png)
내가 적용하려는 곳은 VSPlayerAnim이므로 우클릭 -> Find Skeleton으로 사용중인 스켈레톤인 SK_Mannequin을 찾아주었다.

![블렌드 생성](../images/cpp-animation-create-blend.png)
스켈레톤 우클릭 -> Create -> Blend Space 1D로 블렌드 스페이스를 만들어 주었다. 현재는 속도에 따라 변화하는 애니메이션 블렌드를 만들고자 하므로 축 하나를 사용하는 1D를 사용하였으며, 이름은 VSPlayerLocomotion으로 해주었다.

#### 블렌드 스페이스 편집창
![블렌드 스페이스](../images/cpp-animation-blend-space.png)
만든 블렌드 스페이스를 열었더니 이러한 화면이 나왔다.
스켈레톤이 있는 중앙의 화면 아래의 빈공간에 0.0부터 100.0까지 애니메이션 타임라인과 비슷한 창이 있고, <- None ->이라고 되어있는 것으로 보니, 애니메이션을 변화시키는 기준 축으로 보인다.

#### 축 설정
강의에서 설명한 대로 축을 설정해주었다.
왼쪽 에셋 디테일 탭의 Axis Settings에서 진행하였다.
- Name은 이동속도를 기준으로 애니메이션을 변화시키므로 MoveSpeed로 설정
- Maximum Axis Value는 캐릭터의 최대 걷기 속도에서 약간 더 높은 수치인 600으로 설정
- Grid Division은 축을 몇개 공간으로 나눌지를 나타내는데, 기본 4개이며 5개로 변경
- Snap to Grid는 Grid Division으로 나눠진 n+1(0, 최대 값 포함)개의 경계에 딱 맞게 애니메이션을 배치하게 할 것인지를 결정한다. 여기선 true로 설정
  - ![스냅 미설정](../images/cpp-animation-snap-false.png)
  - ![스냅 설정](../images/cpp-animation-snap-true.png)
  - 빨간색 선이 그리드 경계, 하얀 작은 다이아몬드가 축 값에 따른 애니메이션이다.
  - 위 사진이 Snap to Grid를 설정하지 않은(false) 상태, 아래 사진은 설정한 상태이다. 설정하는 경우 애니메이션이 그리드 경계에만 위치되는 것을 볼 수 있다.
- Smoothing Time은 애니메이션 변경을 부드럽게 하는 값이다. 여기선 0.1로 설정

![애니메이션 지정](../images/cpp-animation-blend-anim-set.png)
위 사진과 같이 속도가 0일땐 아이들, 480일 땐 워크, 600일 땐 조그가 되도록 설정했다.

#### 블렌드의 적용
적용할 블루프린트 애니메이션인 VSPlayerAnim을 펼쳐서 에셋 브라우저에 방금 만든 VSPlayerLocomotion을 검색한 후 드래그하여 가운데 애님그래프에 추가할 수 있었다.

## 스테이트 머신
그대로 블렌드 스페이스를 적용할 수도 있지만, 게임에서 스페이스를 누르면 점프하기도 하는 등 입력이나 기타 상황에 따라 다른 애니메이션을 출력해야 하기에 이를 구현하기 위해 스테이트 머신을 만들어 주었다.

우클릭 후 State Machine을 검색하여 만들 수 있으며, 이름은 Base Locomotion으로 지어주었다. 그 다음 핀을 결과 포즈 노드와 연결해주고 더블클릭하면 애님그래프의 서브 그래프로 들어갈 수 있다.
![스테이트 머신 그래프](../images/cpp-animation-state-machine-graph.png)

서브 그래프에서 똑같이 에셋 브라우저에 VSPlayerLocomotion을 검색해 드래그하면 노드가 생성되지 않고 아래처럼 되는 것을 볼 수 있었다.
![스테이트 머신 그래프에 블렌드 추가](../images/cpp-animation-sm-graph-blend-add.png)
방금 만든 블렌드는 서있기, 걷기, 달리기와 같이 땅에 서 있는 동안의 애니메이션 변화를 담은 것이므로 OnGround라는 이름으로 설정하였다.

![트랜지션 생성](../images/cpp-animation-sm-graph-make-transition.png)
엔트리 노드의 가장자리 클릭 후 OnGround에 드래그하여 화살표를 연결해주었다.
유니티의 Animator의 스테이트 머신과 굉장히 유사하다는 생각을 하게 되었다.

## 속도를 감지하는 애니메이션
현재 상태에서 에디터를 플레이해보면 블렌더 스페이스를 만들기 전과 마찬가지로 Idle 애니메이션이 재생되는 상태로 캐릭터의 위치만 변한다.
즉, 애니메이션이 캐릭터의 속도를 감지하게 하는 과정이 필요하다.

이전에 만든 애니메이션 블루프린트인 VSPlayerAnim을 열어 Base Locomotion 스테이트 머신을 펼쳐보면 아래처럼 전에 설정한 블렌더 애니메이션이 적용되고 있음을 볼 수 있다.
![베이스 로코모션](../images/cpp-animation-base-locomotion.png)

왼쪽의 블렌드 스페이스 노드를 클릭해 오른쪽 디테일 탭을 살펴보면
![디테일](../images/cpp-animation-base-locomotion-detail.png)
MoveSpeed를 어떻게 관리할지(핀으로 지정할지, 다이나믹 밸류로 설정해 외부에서 설정할지, 이벤트 콜을 할지 등)를 정할 수 있다.

다만, VSAnim에서 정의한 변수인 speed나 isJump는 없었는데 이는 VSPlayerAnim의 부모클래스가 Anim Instance이기 때문이다.
따라서 부모를 바꿔줄 필요가 있었다.
![부모 변경](../images/cpp-animation-bp-anim-reparent.png)
위 사진과 같이 Reparent Blueprint를 클릭하여 VSAnim으로 부모를 재설정할 수 있었다.

![디테일 2](../images/cpp-animation-base-locomotion-detail2.png)
부모를 변경하고 나니 MoveSpeed 설정 칸에 프로퍼티로 정의했던 speed와 isJump가 추가되었음을 확인할 수 있었다.

실행하니 속도에 따라 걷기로 서서히 변화하는 모습을 볼 수 있었다.

## 낙하감지
현재는 실행하면 스폰된 캐릭터가 낙하할 때 Idle 애니메이션 상태로 낙하하는 모습을 볼 수 있다.
발 아래에 땅이 있는지를 감지해 낙하 애니메이션을 재생하고자 한다.

VSPlayerAnim의 Base Locomotion SM에 떨어지는 애니메이션인 MM_Fall_Loop를 추가해 OnAir라는 상태로 추가해주었다.
![온에어 추가](../images/cpp-animation-base-locomotion-onair-add.png)

그 후 땅에 있는 상태와 공중에 있는 상태는 서로 오갈 수 있어야 하므로 OnGround -> OnAir 트랜지션과 OnAir -> OnGround 트랜지션을 각각 추가해주었다.
![트랜지션](../images/cpp-animation-base-locomotion-onair-transition.png)

트랜지션 옆의 위아래 화살표로 트랜지션 룰을 설정할 수 있었다.
OnGround > OnAir 트랜지션 옆의 화살표 버튼을 더블클릭해 룰을 펼쳐보니 스테이트를 펼쳤을 때와 비슷한 모습이 나왔는데, 시작 노드에 Can Enter Transition이라는 불리언 핀이 있었다.
![트랜지션 룰](../images/cpp-animation-base-locomotion-onair-transition-rule.png)
OnGround에서 MoveSpeed를 speed로 지정해준 것처럼 여기도 isJump로 지정하였다.

OnAir > OnGround 트랜지션의 경우 룰이 조금 달라진다.
isJump가 False일 때 전환되어야 하는데, 이를 위해 언리얼 블루프린트 수업에서 배웠던 것처럼 빈공간을 우클릭해 isJump의 게터를 가져온 다음 NOT 연산자 노드를 사용해 룰을 구현하였다.
![트랜지션 룰2](../images/cpp-animation-base-locomotion-onair-transition-rule2.png)

## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 12강 애님 인스턴스 클래스 생성과 적용](https://www.ddazua.com/course/view.php?id=3539)
- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 13강 블렌드 스페이스와 스테이트 머신](https://www.ddazua.com/course/view.php?id=3539)
- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 14강 속도를 감지하는 애니메이션](https://www.ddazua.com/course/view.php?id=3539)