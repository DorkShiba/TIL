- 최초작성: 26. 9. 4.
- 최종수정: 26. 9. 18.
- 에디터버전: 5.8.2

## 서론

플레이어 컨트롤러 클래스를 만들었으니, 무브먼트 컴포넌트를 사용해서 이동을 구현해보자.

## 컨트롤러 등록
이전에 만든 컨트롤러 클래스를 게임에 등록해야 한다.

컨텐츠 브라우저의 C++ Classes에서 기본으로 주어진 클래스들 중 (프로젝트명)GameMode란 이름(여기의 경우 VampireSurvivalGameMode)의 클래스를 열어 등록할 수 있다.
![작성한 모습](../images/cpp-movement-gamemode-script.png)

스크립트를 보면 기본컨트롤러로 기본 제공된 블루프린트 컨트롤러 클래스가 등록되어 있는데, 이전에 만든 컨트롤러 클래스를 등록한다.
컨텐츠 브라우저의 적절한 위치에 우클릭 후 Blueprint Class를 클릭하여 새 블루프린트 클래스를 생성한다. 부모 클래스는 이전에 만든 VSDefaultController를 선택한다.

이름은 BP_DefaultController로 하였다.
그 후, 해당 블루프린트 클래스의 경로를 23번째 줄 TEXT() 매크로 안에 넣어 등록한다.

#### * 빌드
컨트롤 + 쉬프트 + B로 빌드를 할 수 있는데, 오류가 날 때가 있다.
```Text

```


#### 프로젝트 세팅 확인
빌드 후 프로젝트 새팅의 Map & Mode를 확인해보면 Default GameMode로 우리가 사용하는 기본 게임모드가 선택되어 있고, 플레이어 컨트롤러 클래스로 방금 만든 블루프린트 클래스가 들어가 있다.

제대로 게임모드가 적용되지 않는 문제가 발생할 수 있다.

## BP_DefaultController
방금 만든 블루프린트 클래스를 더블클릭하면 편집창이 나타나며, 오른쪽에 디테일 탭이 있다.

#### VSDefaultController 작성
우리의 컨트롤러의 이동 로직을 채워야 한다.
이전에 만든 VSDefaultController의 InputMove 메서드를 아래와 같이 작성하였다.
![스크립트]

- 입력값을 2D 벡터로 받기 때문에 언리얼의 벡터 클래스인 FVector2D 사용
- GetCharacter(): 캐릭터를 가져오는 함수
  - ACharacter 클래스를 반환하며, 캐릭터 무브먼트 컴포넌트도 사용할 것이기 때문에 라이브러리를 추가로 임포트한다.
  - GameFramework/Character.h, GameFramework/CharacterMovementComponent.h
- 가져온 캐릭터의 무브먼트 컴포넌트에 AddInputVector() 메서드로 입력 벡터를 더해주어 이동을 구현
  - 입력값으로 FVector를 받기 때문에 타입변환 필요
  - FVector()로 변환 가능한데, 대표적으로 x, y, z값을 모두 넣어주는 방법과 FVector2D를 넣고 z값을 같이 넣어주는 방법 존재
  - 전자의 방식을 사용한다.
  - 우리 프로젝트의 경우, 전방이 x축, 우측이 y축이라 인자를 넘길때 y, x, z(= 0) 순으로 넘겨주었다.

플레이하면 잘 작동한다.


## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 11강 무브먼트 컴포넌트를 사용한 이동](https://www.ddazua.com/course/view.php?id=3539)