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

## 참고 자료

- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 18강 실시간으로 액터 생성하기](https://www.ddazua.com/course/view.php?id=3539)