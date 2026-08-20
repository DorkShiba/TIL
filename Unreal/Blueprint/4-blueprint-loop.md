- 최초작성: 26. 8. 19.
- 최종수정: 26. 8. 20.
- 에디터버전: 5.8.1

## 반복문(loop)

반복문은 For, Foreach, While이 있다. Foreach는 이후에 나오는 배열(Array)와 사용하는 것이기에 해당 문서에선 자세히 다루지 않는다.

## For
![For 루프 노드 모습](../images/blueprint-loop-for-loop.png)

- 아래쪽의 노드는 break가 포함된 노드이다.
- 입력 데이터핀에는 시작 인덱스를 의미하는 First Index와 마지막 인덱스를 의미하는 Last Index가 있으며, 출력 데이터핀에는 현재 인덱스를 의미하는 Index가 있다.
- 후행 실행핀에 Loop Body와 Completed가 있는데, Loop Body는 Index가 First Index ~ Last Index 사이에 있는 동안 실행되는 부분, Completed는 해당 범위를 벗어난 후에 실행되는 부분이다.
- For loop 중간에 벗어나고 싶으면 For Loop with Break 노드를 사용해 벗어나고 싶은 시점의 실행핀을 노드의 Break 노드에 연결한다.

![For with Break 예시](../images/blueprint-loop-for-break-ex.png)
Num의 값과 Index의 값이 같을 때 루프를 탈출하여 Num의 값을 출력하는 모습이다.

![For with Break 예시 출력](../images/blueprint-loop-for-break-ex-res.png)

## While
- For 루프와 매우 유사하다. 불리언 타입의 Condition 입력 데이터핀과 Loop Body, Completed라는 후행 실행핀이 있다.
- 하지만 인덱스를 나타내는 First/Last Index와 Index 핀이 없다.
- While 루프는 Condition이 True인 동안 계속해서 Loop Body의 내용을 실행하고, False가 되면 Completed로 빠져나간다.

## 실습 1 - 0 ~ 10의 합을 For과 While 루프를 이용해 구하라

![For 루프 버전](../images/blueprint-loop-prac1-ans1.png)
- 시작 인덱스를 0, 마지막 인덱스를 10으로 설정한 다음, 0으로 초기화한 Sum 변수에 인덱스를 더해주어 총합을 구한다.

![While 루프 버전](../images/blueprint-loop-prac1-ans2.png)
- 총합을 저장할 Sum, 인덱스를 저장할 Idx 변수를 선언하고 모두 0으로 초기화한다.
- 루프 내에서 Sum에 Idx를 더해준다.
- 그 후, Idx에 1을 더해준다.
- While 루프의 실행조건은 'Idx가 10 이하일 것'이다.
- 따라서, Idx가 11이 되는 순간, Sum은 더이상 더해지지 않고 루프를 탈출한다.

## 실습 2 - 1 ~ 100까지의 숫자를 홀수와 짝수를 나누어 출력하라
출력 예:
1, 3, 5, 7, ..., 99
2, 4, 6, 8, ..., 100

Hint: 문자열의 추가는 Append 노드 사용

![답안 1](../images/blueprint-loop-prac2-ans1.png)
- 인덱스는 1부터 100까지
- 현재 인덱스가 홀수인지 짝수인지를 체크해 분기

![답안 2](../images/blueprint-loop-prac2-ans2.png)
 - 짝수인 경우, 현재 출력문 뒤에 인덱스를 병합
 - 인덱스가 100(짝수의 마지막)이 아닌 경우, 뒤에 콤마(, ) 병합

![답안 3](../images/blueprint-loop-prac2-ans3.png)
 - 홀수인 경우도 동일
 - 콤마 병합여부를 가르는 컨디션이 인덱스가 99(홀수의 마지막)인지가 차이

## 실습 3 - [자료형 파트](./blueprint-data-type.md)의 실습 확장하라
- 주어진 수의 자릿수를 차례로 출력
- 자릿수가 달라져도 적용 가능하도록 확장

출력 예: 35679의 경우
3
5
6
7
9

![답안](../images/blueprint-loop-prac3-ans.png)
 - While 루프 사용, 루프 조건은 Num(주어진 수)가 0보다 큰가
 - Num을 10으로 나눈 나머지가 현재 출력할 자리의 수, 즉 출력하지 않은 수 중 가장 마지막 자릿수
 - 마지막 자릿수를 출력하고 나면 Num을 10으로 나눈 몫을 구해 마지막을 제외한 나머지 자리의 수들을 얻음
 - 이를 반복

## 중첩 반복문

루프 바디 안에 또 다른 루프가 있는 형태가 여러번 반복되는 모습을 말한다.
![중첩 반복문 예시](../images/blueprint-loop-nested-loop.png)

For문 두개를 이용해 만든 간단한 중첩 반복문 예시. Hello 출력을 0~3까지 4번 반복하는 반복문을 0~2까지 3회 반복하므로 Hello는 총 4 x 3 = 12회 출력된다.

## 실습4 - 구구단 1
출력 예시
![예시](../images/blueprint-loop-prac4-ex.png)

답안

n단 출력 시 순서는

- 출력 스트링 초기화
- 1번째 인덱스(= n) * 2번째 인덱스 결과 저장
- 출력 스트링 뒤에 곱셈식 병합
- 2번째 인덱스 1~9 반복
- 안쪽 반복문 종료 후 출력 스트링 출력

![답안1](../images/blueprint-loop-prac4-ans1.png)
- 바깥 반복문의 인덱스는 2~9
- 출력 스트링 초기화

![답안2](../images/blueprint-loop-prac4-ans2.png)
- 안쪽 반복문의 인덱스는 1~9
- 두 인덱스를 곱해 결과 저장

![답안3](../images/blueprint-loop-prac4-ans3.png)
- 출력 스트링 뒤에 (현재 인덱스 1) x (현재 인덱스 2) = (결과)를 병합

![답안4](../images/blueprint-loop-prac4-ans4.png)
- 안쪽 반복문이 끝난 후 출력 스트링을 출력
- 2단 -> 3단 -> 4단 ... 의 순으로 출력됨

## 실습 5 - 구구단 2
출력 예시
![예시](../images/blueprint-loop-prac5-ex.png)

답안

- 실습 4와는 달리 첫번째 출력에서 인덱스1이 아닌 인덱스2가 고정되어 있다.
- 따라서, 바깥쪽 루프의 인덱스를 인덱스2로, 안쪽 루프의 인덱스를 인덱스1으로 설정한다.
- 그 후 과정은 실습 4와 동일하다.

![답안](../images/blueprint-loop-prac5-ans.png)

## 참고자료
- [한창민 언리얼 에디터 강의 - 05 반복문](https://www.youtube.com/watch?v=wnEUyYfc4_4)
- [한창민 언리얼 에디터 강의 - 06 중첩반복문](https://www.youtube.com/watch?v=v5tRVmZN5KI)
- [게임 만드는 건물주 티스토리 블로그 - [UE5/언리얼5] 블루프린트(BluePrint)튜토리얼 - while, for, for-break #7](https://tithingbygame.tistory.com/9)