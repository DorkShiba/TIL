- 최초작성: 26. 8. 19.
- 최종수정: 26. 8. 19.
- 에디터버전: 5.8.1
- 프로젝트명: Blueprint

## 분기문(Branch)

- 노드 검색창에 'if' 혹은 'branch'를 검색하여 Branch 노드를 생성 가능하다.
- 후행 실행핀으로 True와 False가 있고, 입력 데이터핀으로 Condition이란 이름의 불리언 타입의 핀이 있다.
- C++의 if 문에 대응하는 것으로, Condition이 True인 경우 True 실행핀을, False인 경우 False 실행핀을 실행한다.
![브랜치 노드 모습](../images/blueprint-branch-branch_node.png)

## 불리언 관련 연산자
[블루프린트 자료형 파트](./blueprint-data-type.md)에서 숫자형 데이터 간의 사칙연산 연산자를 알아봤는데, 연산결과로 불리언을 뱉는 연산자도 존재한다. 두 데이터를 비교하는 비교 연산자와 불리언 자료들 간의 연산을 다루는 논리연산자가 있다.

#### 비교 연산자
- ==: 두 데이터가 같음을 의미하며, 같으면 True를 다르면 False를 출력한다.
- !=: 두 데이터가 다름을 의미하며, 다르면 True를 같으면 False를 출력한다.
- \>, \<: 부등호 연산자
- \>=, <=: 같음을 포함하는 부등호 연산자

#### 논리 연산자
- &: AND 연산자. 두 불리언이 모두 True이면 True, 하나라도 False이면 False
- |: OR 연산자, 둘 중 하나라도 True이면 True, 둘 다 False이면 False
- NOT: 부정 연산자, True는 False로, False는 True로 변환
- NAND/NOR: 각각 AND와 OR의 부정
- XOR: 배타적 논리합, 두 값이 다르면 True, 같으면 False.
  - 입력이 3개 이상인 경우는 True가 홀수면 True
  - 이러한 성질을 이용해 홀수 패리티에 이용함
- XNOR: XOR의 부정, 언리얼 블루프린트엔 기본 제공 안됨
  
이러한 비교 및 논리 연산자를 사용해 분기의 조건을 정의한다.

## 참고자료
- [한창민 언리얼 에디터 강의 - 04 분기문](https://www.youtube.com/watch?v=cwPVuiTZJtE)