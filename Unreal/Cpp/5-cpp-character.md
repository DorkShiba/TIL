- 최초작성: 26. 9. 29.
- 최종수정: 26. 9. 29.
- 에디터버전: 5.8.2

## 서론
게임을 만들다보면 여러 가지 캐릭터들을 추가로 정의하고 만들게 된다.
기존에 사용하던 기본 제공되는 캐릭터를 상속해 상태나 생명력 등을 가진 우리만의 캐릭터를 만들고, 컨트롤러 분리도 해보았다.

기본제공된 캐릭터 클래스인 VampireSurvivalCharacter의 기능들을 분리해 상속관계를 정리하고자 한다.
이를 위해 새 캐릭터로 기본 캐릭터 역할을 할 VSDefaultCharacter를 만들어주었다. (Character 클래스를 상속하였다)

## 스크립트 작성
VampireSurvivalCharacter는 플레이어 캐릭터를 위해 구현된 캐릭터 클래스이므로 몬스터나 NPC 등을 포함하는 베이스 캐릭터 클래스인 VSDefaultCharacter에는 부적합한 기능들이 몇가지 있다.
따라서, 베이스 캐릭터로서 적합한 기능들을 분리해 VSDefaultCharacter에 가져오려고 한다.

![기본 캐릭터 생성자](../images/cpp-character-1.png)
VampireSurvivalCharacter의 생성자이다.
카메라 붐과 탑다운카메라 컴포넌트를 다루는 로직은 몬스터나 보스에는 필요하지 않다. 따라서 이 기능들은 가져오지 않는다.

기본적으로 플레이어가 아닌 캐릭터들은 카메라 방향에 따라 캐릭터가 회전하지 않으므로 bUseControllerRotation...과 같은 부분은 false로 하는 것이 맞다.

따라서, 카메라 붐과 탑다운카메라 컴포넌트 로직을 제외한 나머지 부분을 그대로 생성자에 가져왔다.

또한 여러 기능들을 사용하기 위해 다음 라이브러리를 임포트했다:
- Camera/CameraComponent.h
- Components/CapsuleComponent.h
- GameFramework/CharacterMovementComponent.h
- GameFramework/SpringArmComponent.h


VSDefaultCharacter의 헤더에는 캐릭터가 가져야할 기본 정보인 현재 생명력과 최대 생명력을 Status 카테고리로 설정하여 float로 정의해주었다. 언리얼에서는 대미지를 float로 전달하기에 생명력도 float로 정의하였다.

#### 상속 재정립
기존엔 VampireSurvivalCharacter가 ACharacter를 상속받아 게임의 기본 캐릭터 역할을 하였으나, 이제는 기본 캐릭터를 VSDefaultCharacter가 대신하게 되었으니 VampireSurvivalCharacter는 VSDefaultCharacter를 상속받게 하려고 한다.

따라서, VampireSurvivalCharacter의 생성자에서 부모인 VSDefaultCharacter에서 실행하는 부분은 지우고 카메라 붐과 탑다운카메라 컴포넌트 로직만 남겨두었다.
![상속 재정립 후의 생성자](../images/cpp-character-2.png)

#### 상속 확인
TopDown/Blueprint의 BP_TopDownCharacter를 열어 Detail 탭에서 VSDefaultCharacter에서 생명력을 정의할 때 설정한 카테고리인 Status를 검색하면 생명력 변수가 표기되어야 한다. 그런데 검색하니 표기되지 않았다.
![Status 검색결과](../images/cpp-character-3.png)

그래서 이 블루프린트 캐릭터의 부모 클래스를 확인하니 캐릭터 최상위 클래스인 Character임을 확인하였다.
![부모 클래스](../images/cpp-character-4.png)

따라서, 3장 애니메이션 파트에서 학습한대로 Reparent 기능을 사용해 VampireSurvivalCharacter로 부모를 변경한 결과 Status 검색 시 생명력 변수를 확인할 수 있었다.
![부모 변경 후 검색결과](../images/cpp-character-5.png)
적당히 둘 다 100으로 설정해주었다.

## 몬스터 캐릭터
플레이어 캐릭터의 기본 기능을 구현하였으니 이제 몬스터 캐릭터를 구현하려고 한다.
TopDown/Blueprint에 VSDefaultCharacter를 상속하여 BP_BasicMonster 클래스를 만들어 주었다.
![몬스터 클래스 생성](../images/cpp-character-6.png)
VSDefaultCharacter를 상속했기에 Status 검색 결과 생명력이 나오는 것을 볼 수 있다. 몬스터 생명력은 30으로 설정해주었다.

#### 컨트롤러 분리
몬스터 클래스의 디테일 탭의 Pawn 패널을 보면 캐릭터에 플레이어가 빙의할 것인지 AI가 빙의할 것인지를 선택할 수 있다.
플레이어 빙의의 경우 Disabled 혹은 몇번 플레이어가 빙의할 것인지를 선택하게 되고, AI 빙의의 경우 Disabled 혹은 어떤 시점에 빙의할 것인지를 선택하게 된다.
빙의 시점은 Placed in World, Spawned, Placed in World or Spawned가 있다. Placed in World는 개발자가 직접 배치한 폰만 빙의, Spawned는 스크립트로 스폰된 폰만 빙의이다. 여기서는 Placed in World or Spawned로 설정하였다.

AI Controller Class에는 어떤 AI가 해당 폰을 컨트롤할 것인지를 선택할 수 있다.

## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 16강 캐릭터와 컨트롤러 분리하기](https://www.ddazua.com/course/view.php?id=3539)