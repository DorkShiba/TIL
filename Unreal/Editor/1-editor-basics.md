- 최초작성: 26. 8. 17.
- 최종수정: 26. 8. 19.
- 에디터버전: 5.8.1

## 개요

- 언리얼 에디터를 설치
- 에디터 구조 및 기초 조작 학습

## 언리얼 프로젝트 폴더의 구조

```text
(Project명)/          
├─ Config/
├─ Content/          
├─ DerivedDataCache/	# 에디터가 자동 생성     
├─ Intermediate/     	# 에디터가 자동 생성
├─ Saved/   			    # 에디터가 자동 생성
└─ Blueprint.uproject         
```

에디터가 자동생성하는 세 폴더는 .gitignore에 기록하여 깃에서 무시하도록 한다.

## 에디터 구조

언리얼 에디터의 구조는 유니티 에디터와 매우 유사하다.

| 유니티 | 언리얼 |
| --- | --- |
| Hierarchy | Outliner |
| Scene | Level |
| Project | Content Browser |
| Properties | Details |

![에디터 구조](../images/editor-basics-editor_structure.png)

#### 차이점

 - 씬을 열기 위해 제어 스크립트를 짜야하는 유니티와 달리, 언리얼은 레벨을 만들면 레벨을 제어하는 '레벨 블루프린트'가 자동 생성된다.
 - 언리얼은 기본적으로 FPS를 기반으로 동작하기에, 에디터 게임 플레이 시, 카메라 위치에서 시작할지(Current Camera Location)와 기본 플레이어 스타트 지점에서 시작할지(Default Player Start)를 정할 수 있다. 또한, 에디터에서 기본적으로 디폴트 플레이어를 만들어준다.

## 에디터 조작

UE4 Classic Layout을 사용할 시 왼쪽에 'Place Actors' 창을 통해 간단히 액터(유니티의 오브젝트와 유사)를 배치할 수 있다.

#### 에디터 단축키
- 액터의 변경: QWER
	- Q: 액터 선택
	- W: 이동
	- E: 회전
	- R: 스케일링
- 편집카메라 이동: 마우스(우) 클릭 + WASD
  - 우클릭 + E/Q: 편집카메라 상하 이동
- 편집카메라 줌 인/아웃: 우클릭 + C/Z
- 편집카메라 회전: 마우스 클릭 + 마우스 회전
- 선택한 액터Focus: 액터 선택 후 + F
- 선택한 액터 표면에 붙이기: 액터 선택 후 + End키
- 편집카메라 액터와 동시이동: 액터 선택 후 + Shift
- 모두저장: CTRL+SHIFT+S
- 에디터 Play: ALT + P
- 에디터 멈추기: Esc
- 액터 복사: CTRL + D (CTRL + C > CTRL + V)


## 액터의 프로퍼티

큐브를 하나 생성하면 여러 프로퍼티가 존재한다.

- Transform: 유니티의 트랜스폼과 같다. Mobility의 경우 이동성을 정의한다.
  - Static: 정적 액터, 플레이 중 속성 변경과 이동이 불가
  - Stationary: 스태틱과 무버블의 중간, 이동이 불가하며 속성변경은 일부만 가능
  - Movable: 이동과 속성 변경이 가능
- Static Mesh: 액터의 메쉬를 의미
- Material: 쉐이더를 기반으로 메쉬를 채우는 텍스처나 리소스

#### 스냅기능

액터의 속성변경을 그리드의 단위에 맞출지를 결정한다
예를들어, 이동에서 스냅 단위를 10으로 맞춘 다음 액터를 x축 이동시키면 좌표가 0 -> 10 -> 20 ... 으로 10씩 변경된다.


## 참고 자료

- [한창민 언리얼 에디터 강의 - 01 에디터 기초](https://www.youtube.com/watch?v=rXJyCxPOa80&feature=youtu.be)
- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 1강 언리얼 소개와 언리얼 C++의 특징](https://www.ddazua.com/course/view.php?id=3539)
- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 2강 언리얼 설치와 프로젝트 생성](https://www.ddazua.com/course/view.php?id=3539)
- [조혁진 뱀파이어 서바이벌로 배우는 언리얼 C++ - 3강 액터에 대한 설명, 그리고 배치](https://www.ddazua.com/course/view.php?id=3539)