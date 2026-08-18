- 최초작성: 26. 8. 17.
- 최종수정: 26. 8. 18.
- 에디터버전: 5.8.1
- 프로젝트명: Blueprint

## 블루프린트 기초

레벨을 생성하면 레벨 블루프린트가 자동 생성된다.
레벨 블루프린트에는 가장 처음에 두 노드가 존재한다.

- Event BeginPlay: 처음 라이프사이클을 돌 때 가장 먼저 실행되는 노드, 유니티의 MonoBehaviour의 Start 함수
- Event Tick: 라이프사이클에서 틱마다 실행되는 함수, 유니티의 MonoBehaviour의 Update 함수
- 각 노드에는 핀이 존재한다. 위의 흰색 화살표 핀을 실행 순서를 나타내는 '실행 핀', 색이 있는 둥근 핀을 데이터 흐름을 나타내는 '데이터 핀'이라 하며, 핀 사이의 연결선을 와이어라고 한다.

빈 공간에 우클릭 후 검색함으로써 원하는 노드를 추가할 수 있다.

로그를 찍기 위해선 'Print String' 노드를 선택한다.
그리고, Event BeginPlay의 오른쪽 실행핀을 Print String의 왼쪽 실행핀과 연결하여 Event BeginPlay -> Print String의 실행 흐름을 완성한다.
![두 노드를 연결한 모습](../images/blueprint-basics-print_string.png)

컴파일 후 플레이를 하면, 왼쪽 위 로그창에 'Hello'라는 문자열이 출력된다.
![출력된 모습](../images/blueprint-basics-print_string_log.png)

'Development Only' 리스트를 열어 로그 출력 시간을 늘리는 등 기타 옵션을 변경할 수 있다.
![개발자 옵션](../images/blueprint-basics-print_string_development_only.png)

#### 블루프린트 편집 단축키
- 줌인아웃: 마우스 휠
- 최대 줌인아웃: CRTL + 마우스 휠
- 노드끄기: ALT+ 노드 클릭
- 노드 중간 연결: CTRL + 노드 클릭
- 컴파일: F7
- 변수사용: 
	- Get: CTRL + 변수 꺼내기
	- Set:  ALT + 변수 꺼내기
- 복사: Ctrl + C
- 붙여넣기: Ctrl + V
- 복제: Ctrl + D
- 주석: C

#### 실습 - 화면에 글자 출력하기

언리얼 엔진의 로그는 아래에서 위의 순서로 출력된다. Bye -> Hi -> Hello World 순으로 출력해보자.
![결과 예시](../images/blueprint-basics-practice_ex.png)

답안:
![답안](../images/blueprint-basics-practice_ans.png)

## 참고자료
- [한창민 언리얼 에디터 강의 - 02 블루프린트 출력](https://www.youtube.com/watch?v=tuQgX8ndFoY)