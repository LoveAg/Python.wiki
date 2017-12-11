## 파이썬 소개
* 파이썬 실행 속도가 느리다. 
* PC 하드웨어 사양이 좋아져서 파이썬 속도 느림이 해결되었다.
* 자바 언어의 모태가 된 언어이다.
* 프로토타입을 위한 개발 언어이다 금방 개발 가능하니까 자바는 협업을 위한 언어*
* 점프 투 파이썬 : 추천 사이트, 추천 책, 공식 홈페이지 Doc가 영어인데 어려울 경우 봐도 무방 

## 파이썬 개발 환경 구축
### 설치
- Python 3.7 : python.org 현재 3.7 버전이 최신. 다운로드 > 실행 시 하단 Add path.. 체크 후 실행 ( 환경설정 추가할 거냐는 옵션인데 하지 않을 경우 실행이 안될 경우가 있으므로 체크 후 설치)
- 개발도구는 여러가지가 있으나 eclipse로 실습(sublime text, editplus,...)
- JAVA, Eclipse 설치 후 http://pydev.org/updates plugin 설치
- eclipse > preference > PyDev - Interpreters - Pythone Interpreter  - Quck Auto-config 선택 

### 프로젝트 생성
1. New Project > Pydev > Python Project (Djang.. WebFramework) > Project Name 넣고 생성
2. 프로젝트 선택 후 우클릭 New > PyDev Module 생성 

### 인코딩
1. Preference > encodig > workspace > UTF-8로 설정

### 실행
- IDLE : 인터프리트 모드로 실행
  1. 코드 바로 확인 가능
  2. 파일로 코드를 저장하여 확인 가능
     - New File > 코드 작성 > 저장 > Run Module > 실행 결과가 나오나 해당 창에서 나오는 것이 아니라 인터프리터 쉘 화면에서 나온다.

- print
```
a = 3
b = 8

print(a, b)
```

- module 파일로 저장하여 그래픽 그리기
```
import turtle

t = turtle.Pen()

// 사각형 그리기
t.forward(100)
t.right(90)
t.forward(100)
t.right(90)
t.forward(100)
t.right(90)
t.forward(100)
t.right(90)

t.shape("turtle")    // 화살표 모양 바꾸기

// 오각형 그리기
t.forward(50)
t.right(72)
t.forward(50)
t.right(72)
t.forward(50)
t.right(72)
t.forward(50)
t.right(72)
t.forward(50)
t.right(72)

// 반복문을 이용하여 동그라미 그리기
for i in range(50):
    t.forward(3)
    t.right(10)
```

## 파이썬 변수와 표현식
- 문장 끝에 세미콜론 같은 것이 없다.
- 블럭이 이어진다는 표시로 : 을 넣어준다. 
- tab을 이용하여 동일한 레벨로 들여쓰기를 잘 해야 한다. (스페이스나 다른 값으로 할 경우 오류 발생한다.)

### 자료형
- 변수 선언 시 주소를 참조하는 객체를 만든다. 다른 언어의 경우 타입을 지정하기 때문에 오류가 발생하는 상황도 파이썬은 객체를 만들기 때문에(변수 선언 시 타입을 지정하지 않는다.) 오류가 나지 않는다.
- Java의 가비지 컬렉터와 Python의 가비지 컬렉터가 동일하다. (돌아가는 방식이 조금 다르다.)
- 천문학적인 값도 표현이 가능하다. (정수의 최대 사이즈가 없어서 가능)

```
t = 9
t = "abc"

>>> t = 9
>>> type(t)   // 자료형을 알아보는 메소드
<class 'int'>
>>> t = "abc"
>>> type(t)
<class 'str'>
>>> t = 4 + 3J
>>> type(t)
<class 'complex'>
>>> t = true
Traceback (most recent call last):
  File "<pyshell#13>", line 1, in <module>
    t = true
NameError: name 'true' is not defined
>>> t = True
>>> type(t)
<class 'bool'>

```

### 주석
홀 따옴표 3개
```
    ''' 주석 '''
    # 한 줄 주석
```

### 변수 
#### 명명규칙
- 대소문자를 구별한다.
- 길이의 제한이 없다.
- 예약어는 사용할 수 없다. (for, True,... 문법을 위해 사용하는 단어)
- 숫자가 첫 글자로 사용될 수 없다.
- 특수문자는 _와 $ 만 가능하다.

#### 값 교환
- 식의 우변을 먼저 실행하고 정리해서 좌변에 있는 변수에 대입하기 때문에 아래 코드가 가능하다.
- 그래서 여러 개의 변수를 한 줄로 한번에 초기화가 가능하다.
```
a = 3
b = 8

'''
c = a
a = b
b = c
'''

a, b = b, a
print(a, b)
```

#### 초기화
- 개수와 순서만 맞으면 아래와 같이 초기화 가능
```
a, b, c, d = 1, 2, 3, 4
print(a,b,c,d)

a = b = c = 3
```

#### 문자열

```

# 문자열 선언
s1 = "abc"
s2 = "철수가 영희에게 \"안녕\"이라고 말했다."
s3 = """abc"""
s4 = '''abc'''
s5 = "abc" + "def"
s6 = "abc\ndef"
s7 = """abc
def
hij """
s8 = "abcdefghij"

print("s1 결과\n" + s1)
print("s2 결과\n" + s2)
print("s3 결과\n" + s3)
print("s4 결과\n" + s4)
print("s5 결과\n" + s5)
print("s6 결과\n" + s6)
print("s7 결과\n" + s7)
print("s8[5] 결과\n" + s8[5])
print("s8[3:7] 결과\n" + s8[3:7]) # 인덱싱 3포함 7미포함
print("s8[-1] 결과\n" + s8[-1])   # 오른쪽에서부터 인덱싱
print("8s[4:] 결과\n" + s8[4:])   # 슬라이싱 4 포함 끝까지
print("s8[:4] 결과\n" + s8[:4])   # 처음부터 4 미포함
print("s8[:] 결과\n" + s8[:])
#print("s8[100]")  인덱스의 범위를 벗어나면 안된다.

----- 결과 -----

s1 결과
abc
s2 결과
철수가 영희에게 "안녕"이라고 말했다.
s3 결과
abc
s4 결과
abc
s5 결과
abcdef
s6 결과
abc
def
s7 결과
abc
def
hij 
s8[5] 결과
f
s8[3:7] 결과
defg
s8[-1] 결과
j
8s[4:] 결과
efghij
s8[:4] 결과
abcd
s8[:] 결과
abcdefghij


# 문자열 연산

apple = 2000
# print("오늘 사과의 가격은"+apple+"원 입니다.")  IndentationError: unexpected indent
print("오늘 사과의 가격은",apple, "원 입니다.")  # , 로 연결 시 값 사이 공백이 들어간다.
print("오늘 사과의 가격은  %s원 입니다." %apple)  # 문자열에서 변수내용을 포함할 수 잇는 출력문자 사용
print("오늘 사과의 가격은 %s원 입니다. 온도  %s도 입니다." %(apple, -2))  #문자열에서 변수내용을 포함할 수 있는 출력문자 사용
print("사과"*5)  # 문자열 반복
print(5*"사과")  # 문자열 반복, 순서를 바꿔도 된다.

---- 결과 -----

오늘 사과의 가격은 2000 원 입니다.
오늘 사과의 가격은  2000원 입니다.
오늘 사과의 가격은 2000원 입니다. 온도  -2도 입니다.
사과사과사과사과사과
사과사과사과사과사과
```

#### 형 변환
```
s = "가격" + str(apple)  #함수 : 정수 -> 문자열
y = "100" 
print(s)
print(y * 2)
print(int(y) * 2)

----- 결과 -----
가격2000
100100
200
```
### 상수
- 값을 바꿀 수 없는 수 : 파이썬에는 상수표현이 없다.
- 변수를 대문자로 표현해서 상수처럼 사용함을 알린다. 

### 연산자
```
# 대입연산자
a, b, c = 1, 2, 3
a = b = c = 3

# 산술연산자
print(3 + 4)   # 7
print(3 - 4)   # -1
print(3 * 4)   # 12
print(3 / 4)   # 0.75
print(3 // 4)  # 0 (나눗셈의 몫)
print(3 % 4)   # 3 (나눗셈의 나머지)
print(3 ** 4)  # 81 (거듭제곱)

# 비교연산자
print(3 <= 4)  # True
print(3 >= 4)  # False
print(3 == 4)  # False
print(3 != 4)  # True

# 논리연산자
print(True and False)  # False
print(True or False)   # True
a = 40

# 비트연산자
# 삼항연산자 
# ( 참 일 경우 실행 코드 if 조건식 else 거짓일 경우 실행 코드)
a = 0 if True else 1            # 0
a = "안녕" if 3 < 4 else "hi"     # "안녕"
a = 7
print("짝수" if a % 2 == 0 else "홀수")

numOfApple = 123
size = 10
# 내 코드 : print((numOfApple // size) + 1 if numOfApple % size >= 1 else (numOfApple // size) )
print(numOfApple // size + (0 if numOfApple%size==0 else 1))
```

### 함수
- import를 코드 중간에 선언해도 가능하다.

```
from math import sqrt # 외부에서 만들어놓은 클래스 OR 함수 OR 메소드 사용할 수 있도록 선언

a = -3
print(abs(a))       # 3 (절대값)
PI = 3.141592
print(round(PI, 5))    # 3 (반올림 , 넘김 인자값대로 소숫점 짜리 출력)
print(max(3, 6))        # 6
print(min(3, 6))        # 3

# eclips에서 ctrl + shift + o 누르면 import 목록이 나온다.
print(sqrt(9))          # 3.0 (제곱근)

name = input("이름을 입력해주세요.")     # 사용자의 입력을 키보드로부터 받아오는 함수
# 입력받은 값은 무조건 문자열
print("입력한 값은",name,"입니다.")

age = input("나이를 입력해주세요.")
print("당신의 10년후 나이는",int(age)+10,"입니다.")

이름을 입력해주세요.Rachel
입력한 값은 Rachel 입니다.
나이를 입력해주세요.36
당신의 10년후 나이는 46 입니다.

print(True)
print(True + 0)  # True : 1 False : 0
print("사과" * 1)
print("사과" * True)
# 사용자의 입력을 받아서 짝수이면 짝수입니다.
num = input("숫자를 입력하세요.")
#print("짝수입니다." if int(num) % 2 == 0 else "홀수입니다.")
s = int(num)
print((s%2==0)*"짝수입니다.")
```

### 조건문
- 파이썬에서 흐름제어 : 삼항연산자, if~else (switch~case 가 없다.)
#### 삼항연산자
```
print( 참 실행문 if 조건식 else 거짓 실행문)
```
#### if문
```
if 조건식 : # : 다음에 블럭이 시작된다는 의미
    참 일 때 실행문
else :
    거짓일 때 실행문

if condition :
    execute
elif condition : 
    execute
else :
    execute
```

```
num = 8
# if (num // 10) >= 1 : 
if 0<=num<10 :
    print("두자리수")
else : 
    print("한자리수")
```

### 반복문
- for, while (do~while이 없다.)
```
for 변수 in range(반복코드) : 
    실행문
# range(5) = 발생기, (0, 1, 2, 3, 4)
```

```
for x in range(5) :
    print(1, end = " ")            # 1 1 1 1 1
print()

for x in range(5) :   # 0부터 5까지(미포함)
    print(x, end = " ")            # 0 1 2 3 4
print()
    
for x in range(1, 4) :  # 1부터 4까지(미포함)
    print(x, end = " ")            # 1 2 3
print()

for x in range(0, 10, 2) :  # 0부터 10(미포함)까지 2만큼씩 증가
    # print(x)            # 0 2 4 6 8
    print(x, end = " ")     # 출력한 후 줄 바꿈
print()

for x in "abcdefghijk" :
    print(x, end = ",")     # a,b,c,d,e,f,g,h,i,j,k,
print()

for x in [3,5,6,8,9] :
    print(x, end = " ")     # 3 5 6 8 9 
print()

for x in range(10, -1, -2) :    # range(시작값, 목표값, 증가값)
    print(x, end = " ")     # 10 8 6 4 2 0 

sum = 0
for x in range(10) : 
    sum += x # sum = sum + x
print(sum)
print()

for x in range(10) :
    if x%2 == 0 :
        print(x, end=" ")
print()

multi=1
for x in range(1, 110) :
    multi = multi * x 
print(multi)
print()

# 별 그리기
import turtle
t = turtle.Pen()

for x in range(5) : 
    t.forward(100)
    t.right(144)

# 소용돌이 그리기
size = 2
for x in range(20) : 
    size += 1
    t.forward(size)
    t.right(20)

---- 결과 ----
0 1 2 3 4 
1 2 3 
0 2 4 6 8 
a,b,c,d,e,f,g,h,i,j,k,
3 5 6 8 9 
10 8 6 4 2 0 
45

0 2 4 6 8 
144385958320249358220488210246279753379312820313396029159834075622223337844983482099636001195615259277084033387619818092804737714758384244334160217374720000000000000000000000000
```

 
