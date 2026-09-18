- 최초작성: 26. 8. 31.
- 최종수정: 26. 9. 18.
- 에디터버전: 5.8.2

## 서론

언리얼 C++ 클래스를 배워보자. [이전](../Editor/4-inputaction.md)에 만든 인풋 액션 및 매핑 컨텍스트를 활용할 플레이어 컨트롤러 클래스를 만들어보자.

## 클래스 생성
콘텐츠 브라우저에서 왼쪽의 파일 구조를 보면 All/C++ Classes란 폴더가 있다. 거기 들어가서 우클릭 후 New C++ Class를 통해 새 클래스 생성이 가능하다.

팝업이 뜨면서 어떤 클래스를 상속할 것인지 선택할 수 있다. 플레이어 컨트롤러를 만들 것이므로 플레이어 컨트롤러를 선택해주고 접근자는 퍼블릭으로 설정한 후 적당한 이름을 짓고 생성한다.
여기선 VSDefaultController로 생성했다.

라이브 코딩이 끝나고 나면 Public이란 폴더가 생성되고, 거기 들어가면 생성한 클래스가 있다.

## 기본 형태
클래스를 생성하면
(프로젝트명)/Source/(프로젝트명)/Public에 헤더파일이,
(프로젝트명)/Source/(프로젝트명)/Private에 cpp 스크립트가 생성된다.

![헤더](../images/cpp-class-newheader.png)
위 사진은 헤더파일의 처음 모습이다. 리플렉션 기능이 존재하는 C#과 다르게 C++엔 리플렉션 기능이 없기 때문에 언리얼에서 해당 기능을 직접 구현해두었다. 상세한 내용은 후에 다룬다.

- UCLASS(): 리플렉션 시스템에 클래스를 추가하는 매크로
- GENERATED_BODY(): 리플렉션 시스템에서 사용하는 정보들을 생성하는 매크로
  - generated.h에 정의되어 있는데, 이 헤더는 헤더들 중 가장 마지막에 include 되어야 한다
- APlayerController 상속: 플레이어 컨트롤러 클래스를 상속하기를 선택했기 때문에 기본 클래스인 APlayerController가 기본적으로 상속되어 있다.

![스크립트](../images/cpp-class-newscript.png)
위 사진은 cpp 스크립트의 처음 모습이다.

## 코드 작성
![헤더 작성](../images/cpp-class-header-write.png)
헤더 파일을 작성한 모습

- UPROPERTY(), UFUNCTION(): UCLASS()와 마찬가지로 각각 프로퍼티와 함수를 리플렉션 시스템에 등록하는 매크로
  - Category: 프로퍼티가 어느 카테고리에 해당하는지
- BeginPlay, SetupInputComponent: 각각 AActor, APlayerController에게서 상속받은 메서드
- InputMove: 직접 정의한 메서드
  - FInputActionValue: 인풋 액션에 따라, 받은 입력을 값으로 변환한 것

![스크립트 작성](../images/cpp-class-script-write.png)


## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 10강 캐릭터 클래스 생성과 입력 시스템 등록](https://www.ddazua.com/course/view.php?id=3539)