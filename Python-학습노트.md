
[인프런 MIT공개강좌 ](https://www.inflearn.com/course/mit-%EA%B3%B5%EA%B0%9C%EA%B0%95%EC%A2%8C-python/)

***

# Unit 1 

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


***

# Unit 2 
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

```python
if <some test> :
   Block of instruction
else :
   Block of instruction
```

```python
if <some test> :
   Block of instruction
elif :
   Block of instruction
else :
   Block of instruction
```

if조건만 단독으로 사용할 수도 있다. 
Boolean Combination : 논리적인 명령문을 가지고 and, or, not으로 조합하여 더 복잡한 명령문을 만들 수 있다. ==> 이것을 test로서 명령문의 값을 사용한다. 
and : 두 인자 모두 true이면 true 
or : 두 인자 중 하나가 true이면 true
not : 두 인자 모두 false이면 true 

각 sequence를 순서대로 테스트 할 수 있다. 
type Boolean : true or false 


iteration or loop 

```python 
y=0
x=3
itersLeft = x
while(itersLeft > 0):
    y = y + x 
    itersLeft = itersLeft - 1 
print y 
```

1. block안에 test를 포함해야한다.(반복문을 빠져나올 수 있게)
   => test는 변하고 있는 변수를 포함해야 한다. 그렇지 않으면 test는 항상 옳을 것이다. 
   => 변수는 loop밖에서 초기화되어야 한다. 그리고 loop내부가 바뀌어야 한다. 그러면 test가 바뀔 것이다. 


***

# Unit 3

DATA : number, string, Boolean 

OPERATION : +, *, and, or 

COMMAND : assignment, input/out, conditionals, loop mechanisms(while)

comment, type checking, branch test == good == good style == good programming

Iterative programs
1. choose variable that "count"
2. initialize outside the loop 
3. setup end test(variable)
4. construct block code : changing variable 
5. what to do when done 

Flow chart 
반복문 : linear process  start -> initialize  varialbe -> test -> branch -> test or output -> branch -> test or output...
조건문 :  start -> test -> branch -> test or output

hand simulate is important 

Defensive programming

Exhaustive enumeration(철저한 계산) 
1.try all reasonable value until you find solution 

for loop 

```python
for <some varialbe> in <some collection>
  block code
```

```python
x = 10
for i in range(1,x) : 
   if x%1 == 0 :
       print 'divisor ', i
```


Tuple : ordered sequence of elements(immutable)

```python 
foo = (1, 2, 3, 4, 5)

selection foo[-1] ## == 5
selection foo[-2] ## == 4
slice foo[1:3] ## == (2,3)
slicing foo[:3] ## == (1,2,3)
slicing foo[2:] ## == (4,5)
```

```python 
x = 100 
divisors = ()
for i in range(1, x):
   if x%i == 0 :
      divisors = divisors + (i, )
```


List 
```python
sumDigits = 0
for c in str(1952):
    sumDigits += int(c)
```

    

