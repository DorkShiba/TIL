- 최초작성: 26. 10. 11.
- 최종수정: 26. 10. 18.
- 에디터버전: 5.8.2

## 서론
한창민 강사의 언리얼 블루프린트 강의에서 진행하는 연습 프로젝트, RGBP(Runner Game with BluePrint)에 관한 문서이다.

기존에 유니티로 만들어진 Temple Run이나 Subway Surfers를 모티프로 하여 러너 게임을 언리얼로 구현하는 것을 목표로하는 연습 프로젝트이다.

이 프로젝트에서 학습할 내용은:
- 실무 게임 개발 프레임워크의 개요
- 현업 게임 개발 스킬
- 블루프린트의 모든 기능

## 프로젝트 생성
RGBP란 이름으로 프로젝트를 생성하고, Main 레벨을 생성하였다.
그 후 Floor의 스케일을 (8, 2, 8)로 설정하였다.
![메인 레벨](../images/blueprint-projectRGBP-1.png)

#### 게임모드 생성
이전 프로젝트와 달리 이번에는 레벨 블루프린트를 사용하지 않게 되었다.
소규모 프로젝트에선 편리한 면이 있지만, 하나의 레벨에 종속적인 점 등 여러 면에서 불편한 점이 많기 때문이다.
그 대신, GameModeBase를 상속한 블루프린트 클래스인 GM_Runner를 생성하여 게임 로직을 관리하게 되었다.

![월드 세팅](../images/blueprint-projectRGBP-2.png)
맨 위 툴바에서 Window/World Settings를 통해 월드 세팅을 열면 게임모드 설정칸이 있다.

![게임모드 설정](../images/blueprint-projectRGBP-3.png)
생성한 프로젝트는 위 사진과 같이 게임모드가 기본적으로 지정되어 있어 레벨에 직접 플레이어나 플레이어 컨트롤러를 배치하지 않아도 플레이를 하면 자동으로 플레이어(폰)나 플레이어 컨트롤러가 생성되었다.
이제 내가 만든 폰이나 플레이어 컨트롤러 등이 생성되기를 원하므로, 이를 위해서는 직접 게임모드를 만들어 사용하도록 지정해야 한다. GameMode Override에 방금 만든 GM_Runner를 지정해주었다.

![게임모드 설정 2](../images/blueprint-projectRGBP-4.png)
그랬더니 아래의 여러 클래스를 지정할 수 있게 되었다.

#### 폰 생성
게임에서 플레이어로 사용할 폰을 생성해준다.
Pawn을 상속하여 BP_RunnerPlayer란 이름으로 생성해주었다.
![폰 모습](../images/blueprint-projectRGBP-5.png)

![스프링 암](../images/blueprint-projectRGBP-6.png)
또한, 스프링 암을 통해 캐릭터에서 일정 위치에 카메라가 위치하게 하였다.

## 입력처리: 레거시와 향상된 입력
#### 레거시 입력처리
위 툴바에서 Edit -> Project Settings -> Engine -> Input을 통해 들어가 입력값을 설정한다.
![레거시 입력](../images/blueprint-projectRGBP-7.png)

위 화면의 맨 위 Bindings에서 Action Mapping과 Axis Mapping을 관리할 수 있는데, 액션 매핑은 공격, 점프처럼 단일 입력을 담당하고 축 매핑은 보통 -1.0 ~ 1.0으로 처리되어 이동이나 회전처럼 범위 내의 축 기반 입력처리를 담당한다.

옆의 + 버튼을 누르면 아래와 같이 입력 매핑이 추가되며, 해당 매핑에 대응하는 입력도 설정할 수 있다. 일단은 액션 매핑에 LEFT, RIGHT 입력을 매핑하였다.
![레거시 입력 매핑](../images/blueprint-projectRGBP-8.png)
이동은 주로 축 매핑으로 사용하지만, 템플런과 같은 러너게임에선 좌우 이동 시 정해진 트랙 혹은 레일로 이동하는 경우가 많다. 이러한 이동은 액션 매핑으로 관리해 단일 행동으로 구현하는 것도 좋기 때문에 여기선 액션 매핑으로 설정하였다.

앞에서 입력 매핑을 하면 다른 블루프린트에서 Action Events -> (설정한 매핑 이름)으로 접근이 가능하다.
![레거시 입력 매핑 사용](../images/blueprint-projectRGBP-9.png)

#### Lerp: 선형보간
이동을 할 때 add actor local offset이나 set actor location으로 구현하는 경우가 많다.
이 때 좀 더 부드럽게 이동하고 싶은 경우에 사용하는 기능이 있는데, Lerp로, 선형보간 함수이다.

시작값 a, 타겟값 b, 알파값 t를 입력으로 받아 a와 b 사이 보간된 값을 반환하는 함수이다.
```Math
Lerp = a(1-t) + bt
```

식은 위와 같으며, 알파가 0이면 시작값을, 1이면 타겟값을 그대로 반환하며 0.5이면 둘의 정확히 중간값을 반환한다.

알파값을 0.5와 같이 어떤 고정된 값으로 둘 수도 있지만, 보통 시간을 기반으로 제어한다. (지금까지의 경과시간) / (총 변화시간)으로 관리하며, 틱 이벤트에 Lerp를 두고 틱마다 deltaSecond / (총 변화시간)을 더해주는 방식을 사용한다.

알고리즘을 정리하면:
```Text
입력받을 시
currentLocation, targetLocation, duration 설정
alpha <- 0

Event Tick:
    alpha <- alpha + (deltaSecond / duration)
    actor location <- Lerp(currentLocation, targetLocation, alpha)
```

![Lerp의 활용](../images/blueprint-projectRGBP-10.png)
![Lerp의 활용 2](../images/blueprint-projectRGBP-11.png)

## LevelManager
현재 사용 중인 BP_RunnerPlayer의 코드에는 하드코딩된 부분이 몇가지 있다. 이전의 Lerp를 활용한 코드에서도 이동시 걸리는 시간을 나타내는 변수 duration을 클래스 내부의 필드로 정의하여 사용하였다.
입력 시 이동을 하는 함수 MoveLerp의 경우도 이동할 거리를 -500이나 500으로 직접 넣어서 함수에 전달한다.
이러한 값들을 LevelManager라는 객체에 모두 모아 저장하고, 각 클래스에서는 레벨매니저를 참조하여 필요한 값들을 가져오도록 하면 편리할 것이다.

![레벨매니저 내 필드](../images/blueprint-projectRGBP-12.png)
위와 같이 폰에서 사용할 필드들을 모아 관리하게 하였다. distance의 경우, 이제 좌우 이동시 위치할 곳을 BP_Point라는 객체를 두어 해당 객체의 위치로 관리하게 되어 이제는 사용하지 않게 되었다.

![레벨매니저 불러오기](../images/blueprint-projectRGBP-15.png)
![MoveLerp](../images/blueprint-projectRGBP-13.png)
![Lerp alpha](../images/blueprint-projectRGBP-14.png)

## 블루프린트 라이브러리
블루프린트엔 두 가지 라이브러리가 있는데, 매크로 라이브러리와 함수 라이브러리가 그것이다.
차이를 정리하자면,

|항목|함수|매크로|
|---|---|---|
|기능|특정 작업을 수행하는 코드 블록|여러 노드를 묶어 흐름을 제어하는 블록|
|출력|하나의 결과|여러 개 결과 반환 가능|
|호출 방식|호출 시 실행|실행 시점에 코드에 삽입|
|성능|호출 오버헤드 있음|호출 오버헤드 없음|
|사용 목적|명확한 작업 수행|복잡한 로직 재사용|
|상태 변경|불가|가능|

함수 라이브러리는, 컨텐츠 브라우저에서 우클릭 > Blueprint > Blueprint Function Library로 생성 가능하며, FuncLibrary라는 이름으로 일단 생성해주었다. 이름으로 라이브러리 내 함수를 참조하진 않으므로 라이브러리 이름은 여기서는 중요치 않다.
더블클릭으로 열면 블루프린트 클래스 에디터와 유사한 창이 뜨며, 왼쪽의 함수 리스트에서 원하는 함수를 정의할 수 있다.
![함수 라이브러리](../images/blueprint-projectRGBP-16.png)

위 사진과 같이 레벨매니저의 참조를 가져오는 FGetLevelManager를 정의하였다.
다른 블루프린트에서 사용하는 것은 다른 일반적인 함수를 쓰는 것처럼 우클릭 후 함수 이름을 검색해 사용하면 된다.

실행핀 없이 데이터핀만 사용하고 싶으면 디테일 탭에서 Pure를 체크하면 된다.

매크로 라이브러리는 Blueprint > Blueprint Macro Library로 생성 가능하며, MacroLibrary라는 이름으로 생성하였다.
![매크로 라이브러리](../images/blueprint-projectRGBP-17.png)
함수 라이브러리와 유사하지만, 반환루트가 여러개가 가능하다는 것이 차이이다.

## 참고자료
- [한창민 언리얼 에디터 강의 - 10 11 01](https://youtu.be/Bd_0j6RLECg)
- [한창민 언리얼 에디터 강의 - 10 18 01](https://youtu.be/ofmPWYcDB9c)
- [한창민 언리얼 에디터 강의 - 10 18 02](https://youtu.be/f19d2WB3uHk)
- [한창민 언리얼 에디터 강의 - 10 18 03](https://youtu.be/B9_91ZVG-Gg)