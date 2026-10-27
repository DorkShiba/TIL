- 최초작성: 26. 10. 27.
- 최종수정: 26. 10. 27.
- 에디터버전: 5.8.2

## 서론


## 공격 액터
지금까지는 WeaponBaseComponent에서 공격 기능을 로그만 띄우게 하였는데 본격적으로 공격을 구현하고자 한다. 이를 위해 블루프린트 액터, Fireball을 생성하였다.
![에디터](../images/cpp-spawnactor-1.png)

파이어볼이므로 구를 하나 넣어주었고, 기본으로 주어지는 DefaultSceneRoot 대신 추가한 구를 루트로 사용하고자 하여 Sphere를 DefaultSceneRoot로 드래그하여 구가 루트가 되도록 지정한 상태이다.

블루프린트 클래스를 만들었으니 c++ 스크립트에서 사용해야 한다. 이 액터를 사용할 클래스로 WeaponBaseComponent를 상속하여 WeaponFireball을 생성하였다.

![헤더파일](../images/cpp-spawnactor-2.png)
TSubclassOf<>는 <>안의 클래스의 자식 클래스를 변수에 담을 수 있게하는 클래스로, Fireball이 액터를 상속하므로 AActor로 설정하였다.
WeaponBaseComponent에서 UCLASS 매크로를 통해 클래스 그룹과 블루프린트에서의 스폰가능 여부를 설정했기에 여기서도 똑같이 해주었다.

![스크립트](../images/cpp-spawnactor-3.png)
만약 블루프린트에서 fireball 클래스를 지정하지 않았다면, 컨스트럭터 헬퍼로 직접 클래스를 찾아온다.
생성한 파이어볼의 위치는 컴포넌트의 소유자(캐릭터)의 위치로 하였다.

```C++
bool SetActorLocation(const FVector& NewLocation,
        bool bSweep=false, FHitResult* OutSweepHitResult=nullptr,
        ETeleportType Teleport = ETeleportType::None)
```
- bSweep: 목표지점으로 이동하는 중에 무언가에 막힐 것인지
- OutSweepHitResult: 막힌 결과
- Teleport: ETeleportType은 액터/물체를 강제로 이동시킬 때 물리엔진을 어떻게 처리할지 결정하는 열거형이다
  - ETeleportType::TeleportPhysics: 물리속도가 변하지 않음, 충돌 발생하지 않음
  - None: 이동 전후위치를 반영해 물리속도 반영
  - ResetPhysics: 이동과 동시에 기존의 물리 속도를 0으로 초기화

#### 파이어볼 무기 지정
BP_TopDownCharacter에서 기존에 컴포넌트로 들어가있던 WeaponBaseComponent를 지우고 새로만든 WeaponFireball을 넣어주었다.

![클래스 지정상태](../images/cpp-spawnactor-4.png)
생성자에서 컨스트럭터 헬퍼를 통해 파이어볼의 클래스를 지정해주었기에, 디테일 탭에서도 클래스가 지정되어 있는 모습을 볼 수 있다.
쿨다운을 2.0으로 설정한 후 플레이해보았다.

![테스트](../images/cpp-spawnactor-5.gif)

#### 몬스터 AI 컨트롤러 생성
몬스터의 동작을 담당하는 AI 컨트롤러를 만들어주었다.
C++ 폴더에서 aicontroller 클래스를 상속하여 DefaultMonsterAI란 이름으로 만들어주었다.

![헤더파일](../images/cpp-aicontroller-5.png)
헤더파일엔 생성자와 틱 이벤트만 먼저 정의해주고 스크립트를 작성하였다.

![스크립트](../images/cpp-aicontroller-6.png)
생성자에서는 틱 이벤트를 사용하기 위해 활성화를 해주었다.
틱 이벤트에서는 플레이어 컨트롤러를 이용해 플레이어 캐릭터와 나(몬스터)의 무브먼트 컴포넌트를 이용하여 방향 벡터를 생성해 간단한 이동로직을 작성하였다.
싱글플레이 게임이므로 GetFirstPlayerController 함수를 사용하였다.

![컨트롤러 등록](../images/cpp-aicontroller-7.png)
만든 ai 컨트롤러를 사용 중인 몬스터인 BP_BasicMonster에 등록한다.
디테일 탭의 Pawn 패널에서 AI Controller Class에 방금 만든 DefaultMonsterAI를 등록해주었다.

## 테스트
레벨에 BP_BasicMonster를 몇 개 배치한 후 테스트 플레이를 해보니 몬스터들이 잘 따라오는 것을 볼 수 있었다.
![테스트](../images/cpp-aicontroller-8.gif)

테스트 영상을 보면 몬스터들이 캐릭터를 바라보지 않고 이상한 방향을 바라보고 있다.

#### 몬스터 수정
BP_BasicMonster에서 풀 블루프린트 에디터를 사용하여 문제를 고쳐주었다.
![풀 에디터](../images/cpp-aicontroller-9.png)
![풀 에디터 2](../images/cpp-aicontroller-10.png)
언리얼 블루프린트 수업에서 블루프린트를 다룰 때 보던 에디터 창이 나타났다.

![뷰포트](../images/cpp-aicontroller-11.png)
뷰포트로 가서 보니 메쉬가 캡슐보다 살짝 위로 떠 있는데다 방향도 캡슐방향과 맞지 않았다.
그래서 아래로 살짝 내려주고 회전시켜서 캡슐과 맞춰주었다.
![수정 후](../images/cpp-aicontroller-12.png)

또한 몬스터의 속도가 빠르다고 판단해 캐릭터 무브먼트 컴포넌트에서 최대 걷기 속도를 300으로 설정하였다.

![테스트 2](../images/cpp-aicontroller-13.gif)
몬스터들이 제대로 플레이어를 바라보며 느린 속도로 다가오는 것을 볼 수 있다.

## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 17강 다가오는 AI 컨트롤러 제작하기](https://www.ddazua.com/course/view.php?id=3539)