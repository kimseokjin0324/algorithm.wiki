## 조건판단과 분기
#### 정숫값의 부호(양수/음수/0)를 판단하여 출력하는 프로그램을 작성
#### 리스트 예제

## 연산자와 피연산자
프로그래밍 언어에서 +,-등의 연산 기호를 연산자(operation)이라고 부름  
그리고 연산의 대상이 되는 것을 피연산자(operand)라고 부름  
> ex) a>b    - a,b는 피연산자, >는 연산자

#### 연산자는 피연산자의 수에 따라 3종류로 분류됨
> 단항 연산자(unary operator) - 피연산자가 1개. `예) a++`  
> 2항 연산자(binary operator) - 피연산자가 2개. `예) a<b`  
> 3항 연산자(ternary operator) - 피연산자가 3개. `예) a?b:c`

특히 조건연산자(conditaional operator) `?:`는 자바에서 유일한 3항 연산자이다.  
식 a?b:c는 a가 true면 b, false면 c를 반환 
> a=(x>y)?x:y;  - x>y가 true인경우 x반환 false인 경우 y 반환  
> System.out.println((c==0)? "c는 0":"c는 0이아님");  - c==0이 true인경우 "c는 0"반환,false인경우 "c는 0이아님"반환  

### 순서도의 기호
문제에 대한 정의,분석,해법을 그림으로 표현하는 순서도(flowchart)의 대표적인 용어와 기호를 살펴봄  
#### 프로그램 순서도
프로그램 순서도(program flowchart)에 사용되는 기호
