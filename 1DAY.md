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
### 자료형
- 변수 선언 시 주소를 참조하는 객체를 만든다. 다른 언어의 경우 타입을 지정하기 때문에 오류가 발생하는 상황도 파이썬은 객체를 만들기 때문에(변수 선언 시 타입을 지정하지 않는다.) 오류가 나지 않는다.
- Java의 가비지 컬렉터와 Python의 가비지 컬렉터가 동일하다. (돌아가는 방식이 조금 다르다.)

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
```

### 변수 값 교환
- 식의 우변을 먼저 실행하고 정리해서 좌변에 있는 변수에 대입하기 때문에 아래 코드가 가능하다.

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