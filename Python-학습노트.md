
# 1주차

[인프런 MIT공개강좌 ](https://www.inflearn.com/course/mit-%EA%B3%B5%EA%B0%9C%EA%B0%95%EC%A2%8C-python/)


***


Think like computer Scientist

- what is computation 

- recipe -> interpreter

- stored programming computer 
== 모든 recipe는 PC의 메모리상 데이터로 존재하고 있고, 우리는 메모리의 위치를 가리키는 명령번지 레지스터(Program counter)[일반적으로 순서상 첫 번째 명령]를 가공/재가공해서 다시 메모리로 가져다 놓는다. 
== recipe를 실행하면 레지스터는 명령을 순차적으로 실행하는데 이명령들 중에는 테스트(true, false)가 포함된다. 
== 결과적으로 입력받은 값으로 우리가 원하는 값을 만들어 내는 것이 programing!
==> 그러므로 시퀀스의 design recipe가 중요하다. 

- 가장좋은 언어는 없다. 


- 언어의 판단
 1. high level language vs low level
 2. General vs targetted
 3. interpreter vs compiled

 Python : high, General, interpreter 

- Syntax : what are the legal expression   {lots of help}
- static semantics : which program are meaningful  {Some help}
- Semantics : what does programing 


Value 
1. Number : ex) 1, 3,233.4443  -  type {INT,  FLOAT}
2. string : "auto", "mom"    -  type{STRING}

operator 
1. 사칙연산 : +, -, *, / 

value & type
combine expression : operand & operator 
interpreter : eval & prints 
script : no print unless explicit 


type checking 
operator procedure 
우선순위 : ** > *,/ > +,_
의심이 들때는 ()를 사용

변수Assignment ex) x=3  value에게 링크, 포인터를 준다. 

type of valuable 

dynamic type 

don't change type 
value used any place 

statements = legal command ex)print, assignment 

comment = # 

branching program : 어떤 세트에 기반하여 명령문의 순서를 바꿀 수 있는 것, 테스트는 대부분 변수 
conditional은 : 이 중요하다. 명령의 블록을 식별. :은 블록의 시작, carriage는 끝 

if<some test> : 
  |
  | Block of instruction
  | 
else : 
  |
  | Block of instruction
  |

if조건만을 사용할 수 있다. 

반복문 

조건문

분기문 






