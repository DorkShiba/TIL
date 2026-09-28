- 최초작성: 26. 9. 28.
- 최종수정: 26. 9. 28.
- 에디터버전: 5.8.2

## 서론

컴포넌트를 이용해 캐릭터에 다양한 기능들을 추가해줄 수 있다.

우리가 지금까지 사용하던 캐릭터이자 기본으로 주어지는 블루프린트 Character 클래스인 BP_TopDownCharacter를 펼쳐보면 왼쪽에 해당 캐릭터 클래스에 포함되는 컴포넌트들을 볼 수 있다.
![컴포넌트들](../images/cpp-component-1.png)
Camera와 Character Movement 사이의 가로선은 실체가 있는 컴포넌트인가 아닌가를 가르는 구분선이다.

무브먼트처럼 실체가 없는 컴포넌트로 무기를 추가하여 컴포넌트가 직접 주위를 공격하도록 하고자 한다.

## 새 컴포넌트 생성
C++ 폴더의 Public 폴더에 새로운 퍼블릭 클래스를 생성하였다. 액터에 부착하는 컴포넌트 클래스이므로 부모는 ActorComponent로 하였고, 무기 컴포넌트의 기본형으로 구현할 계획이라 WeaponBaseComponent란 이름으로 생성하였다.

#### 컴포넌트 클래스 헤더 작성
![헤더파일 처음모습](../images/cpp-component-2.png)
BeginPlay() 함수와 TickComponent() 함수가 기본적으로 정의되어 있는 것을 볼 수 있었다. 함수 이름과 주석으로 보아 유니티의 MonoBehaviour의 Start() 함수와 Update() 함수에 대응되는 것임을 알 수 있었다.

WeaponBaseComponent는 무기 컴포넌트의 베이스이므로 무기들이 공통으로 가져야 할 변수들을 정의해줘야 하는데, 자식 클래스들이 이를 사용해야 하므로 프로텍티드로 정의해주었다.
![작성된 헤더](../images/cpp-component-3.png)

#### 컴포넌트 클래스 스크립트 작성
![작성된 스크립트 1](../images/cpp-component-4.png)
틱 이벤트를 여기서는 사용할 것이기에 bCanEverTick는 true로 설정하였으며, 자세한 공격로직은 몬스터 구현 후로 미룰 예정이므로 지금 시점에선 메시지 로그만 띄우도록 하였다.

![작성된 스크립트 2](../images/cpp-component-5.png)
TickComponent 함수이다. 간단히 쿨타임을 계산하여 공격함수를 실행하는 타이머 기능을 구현했다.
현재시간을 받아올 때 GetOwner를 이용해 컴포넌트를 소유중인 액터를 얻어왔는데, 유니티 MonoBehaviour의 내장 필드인 gameObject와 같다고 생각했다.

#### 컴포넌트 부착
BP_TopDownCharacter를 열어 왼쪽의 컴포넌트 탭의 + Add를 클릭하여 방금 만든 WeaponBaseComponent를 추가해주었다.
![컴포넌트 추가](../images/cpp-component-6.png)
따로 모양이나 실체를 추가해주지 않아 가로선 아래에 Character Movement 컴포넌트와 함께 위치하게 되었다.

![컴포넌트 설정](../images/cpp-component-7.png)
헤더 파일에서 쿨다운 변수를 BlueprintReadWrite로 설정했기에 블루프린트 클래스인 BP_TopDownCharacter에서도 쿨다운 변수를 설정해줄 수 있었다. 일단은 1.5초로 설정하였다.

![플레이 화면](../images/cpp-component-8.png)
플레이하니 공격 함수가 제대로 호출됨을 알 수 있었다.

## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 15강 오브젝트의 기능을 추가하는 컴포넌트 클래스](https://www.ddazua.com/course/view.php?id=3539)