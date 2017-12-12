* for : 회수, 범위를 미리 알 경우
* while : 회수, 범위를 미리 모를 경우

* 시퀀스 자료타입(순서가 있는) : 문자열, 리스트, 튜플, range()

### List
```
s = [1,2,3,4]
print(s)            # [1, 2, 3, 4]
print(s[2])         # 3
print(s[1])         # 2
print(s[1:3])       # [2, 3]

for x in s :
    print(x, end=", ")      # 1, 2, 3, 4
print()

s.append(5)
print(s)                    # [1, 2, 3, 4, 5]

s = [3, 3.14, "abc"] # 다른 타입의 데이터도 저장 가능
print(s)                    # [3, 3.14, 'abc']

s = [[1,2,3], 3.14, ["a", "b"]]  # List도 List의 원소가 될 수 있다.
print(s[0][1])

print(len(s))   # List의 원소 개수
for x in range(len(s)) : 
    print(s[x])
    
s = [5,6,7]
s[0] = 100      

s = []      # 공백리스트 선언
s = list()
s = list(range(5))
print(s)
s = list("abcdef")
print(s[0], s[-1], len(s))      # a f 6
s1 = [3,4]
s2 = [6,7]
s3 = s1 + s2
print(s3)       # [3, 4, 6, 7]
s4 = s1 * 3     # list 원소 반복
print(s4)       # [3, 4, 3, 4, 3, 4]
print(max(s2))  # 7

s = ["a", "b", "c", "d"]
s = list("abcd")
s.append("e")       # 맨 뒤에 추가
s.insert(1, "x")    # 원하는 위치에 추가
print(s)            # ['a', 'x', 'b', 'c', 'd', 'e']

if "x" in s :   # list 안에 "x" 원소의 존재 여부
    print("x 존재함 참")        # x 존재함 참
    
print(s[0])         # a 해당 인덱스의 데이터
print(s.index("a")) # 0 해당 원소의 index 위치 반환

s.pop(2)    # 해당 인덱스의 원소 삭제
print(s)            # ['a', 'x', 'c', 'd', 'e']

s1 = [1,2,3]
s2 = [1,2,4]
print(s1<s2)        # True

s = [4,1,7,2,9,3]
print(s)            # [4, 1, 7, 2, 9, 3]
s.sort(reverse = True)  # 정렬 내림차순
print(s)            # [9, 7, 4, 3, 2, 1]
```

### List Comprehensions
```
s = [y for y in range(5)]
print(s)                                # [0, 1, 2, 3, 4]
s = [y for y in range(5) if y%2==0]
print(s)                                # [0, 2, 4]

s = [x*y for x in range(2,5) for y in range(1,5)]
print(s)                                # [2, 4, 6, 8, 3, 6, 9, 12, 4, 8, 12, 16]             

list1 = ["apple", "banana", "orange", "cherry"]
s1 = [x for x in list1]
print(s1)                               # ['apple', 'banana', 'orange', 'cherry']
s2 = [len(x) for x in list1]
print(s2)                               # [5, 6, 6, 6]

# 구글 입사 문제 : 1000부터 8888까지 "8" 개수 구하기
print(sum(str(i).count("8") for i in range(1000, 8889)]))
```

### File
```
f = open("D:\\python\\workspace\\Day2\\sample.txt")     # 파일의 경로

list1 = []
#파일의 한줄씩 읽어오기
for line in f.readlines() :
    list1.append(line.strip())                           # strip 앞뒤 공백 삭제
    
print(list1)                                             # ['abc 123 xyz', 'abc', 'def', 'xyz', 'opqe', 'qwe', 'asdf', 'zxcv']
```

### Tuple
- 값을 변경할 수 없다. 변경하면 안되는 데이터 저장할때 사용한다.
- 순서가 있는 묶음이다.
- 리스트보다 접근 속도가 빠르다.
- 리스트 [], 튜플 () 로 표현
- 서로 다른 타입도 저장할 수 있다.

```
color = ("red", "yellow", "blue")
print(color)                        # ('red', 'yellow', 'blue')

s = (1,2,3)
print(s)                            # (1, 2, 3)

# 서로 다른 타입도 저장할 수 있다.
s = (1, "abc", 3.14)                # (1, 'abc', 3.14)
print(s)
print(s[1])                         # abc

# 공백 튜플
t = ()
t = tuple()

# 원소 1개짜리 튜플
t = (6)
print(type(t))                       # <class 'int'>       
t = (6, )
print(type(t))                       # <class 'tuple'>

t = tuple(['a', 'b', 'c', 'd'])
print(t)                             # ('a', 'b', 'c', 'd')

x = 3
y = 6
#x,y = y,x 
(x, y) = (y, x)
print(x, y)                          # 6 3

name = ("철수", "찬호", "지성")          # 투플 패킹 : 튜플 변수에 값을 저장하는 과정
a, b, c = name                       # 튜플 언패킹 : 저장된 튜플에서  값을 읽어오는 과정
print(a, b, c)                       # 철수 찬호 지성
```

### Set
- 중복이 허용되지 않는다.
- 변경이 가능하다.
- 순서가 없다. (시퀀스 자료타입이 아니다.) 인덱싱, 슬라이싱이 불가하다.
- 수학에서 표현하는 집합의 개념과 유사하다.
- 다양한 타입이 저장 가능하다.
- 불변 데이터만 원소로 가질 수 있다. ( hashing 기법 사용으로 검색이 빠르다.)

```
l = [1,1,1]             # list
l = (1,1,1)             # tuple
l = {1,1,1}             # set
print(l)                # {1}
print(len(l))           # 1

# l = {}          # set으로 인식 하지 않고 dict로 인식한다.
l = set()
l = set("banana")
print(l)                # {'a', 'b', 'n'}

if "a" in l :
    print("a가 들어잇다.")
    
for x in l :
    print(x)            # b n a 실행할때 마다 값의 순서는 바껴서 출력된다.
    
print(l)                # {'n', 'a', 'b'}
print(sorted(l))        # ['a', 'b', 'n']  정렬을 위해서 순서가 필요하기 때문에 list로 변환된다.

l = {1, 3.14, "a", (1,2)}   
print(l)                # {(1, 2), 1, 'a', 3.14}

l.add(9)
print(l)                # {(1, 2), 1, 3.14, 9, 'a'}
l.update([1,2,1,1,3])
print(l)                # {(1, 2), 1, 3.14, 2, 3, 9, 'a'}

l.discard(2)            # 데이터 삭제
print(l)                # {(1, 2), 1, 3.14, 3, 9, 'a'}

l.clear()               # 초기화
print(l)                # set()

a = {1,3,5}
b = {2,3,4}
print(a | b)            # {1, 2, 3, 4, 5} 합집합
print(a & b)            # {3}             교집합
print(a - b)            # {1, 5}          차집합

```

### Dictionary
- {key:value, key:value, ...}
- 키는 유일한 값(중복불가), 값은 변경가능하다.
- 순서가 없어 인덱싱이 불가능하다.

```
d = {10:3, 20:9, 30:27, 30:100}
print(d)                                # {10: 3, 20: 9, 30: 100}
print(d[10])                            # 3  인덱싱은 불가, 키로 값을 얻어올 수 있다.
d.pop(20)                               # 해당 키 값의 자료를 삭제
print(d)                                # {10: 3, 30: 100}
for i in d :
    print(i)                            # 10 30 키 출력

for i in d.values() :
    print(i)                            # 3 100 값 출력
    
for i in d.items() :
    print(i)                            # (10, 3) (30, 100) 키, 값 출력

myDic = {"apple":"사과", "banana" : "바나나", "orange": "오렌지"}
print(myDic["banana"])                  # 바나나

word = input("찾을 영단어를 입력하세요.")
print(myDic[word])                      

# 사전의 함축
# [표현식 for x in range(5) if 조건식]   리스트의 함축
# {표현식 for x in range(5) if 조건식}   Dict의 함축
d = {x : x * 3 for x in range(4) }
```

## 함수
- 반환값을 여러개 보낼 수 있고 tuple로 만들어서 보낸다.
- 함수 vs 메서드
  * 함수 : class 밖에 존재
  * 메서드 : class 안에 존재, 첫번째 인자 self

```
def 함수명 (인자값, 인자값) : 
    실행문
    return 반환값, 반환값 

# 권장사항
def 함수 
def 함수
...

def main() :
    함수호출
    함수호출

main()
```

### 인수
- 디폴트 인수 : 기본값이 지정되어 생략가능, 위치인수보다 뒤에 와야 한다.
- 위치 인수 : 순서가 중요, 앞 쪽부터 순서대로 대입된다.
- 키워드 인수 : 매개변수명에 직접 대입, 순서가 바껴도 괜찮다, 위치 인수보다는 뒤에 와야 한다. ( sum(x=1, y=2, z=3) )

### Overloading  
- 함수, 메서드, 생성자의 이름을 동일하게 사용하는 기법, 파이썬에는 없다.
- 매개변수의 수가 달라도 이름이 동일하면 사용할 수 없다.
- Default argument : 기본값 인자
```
def sum(x, y, z=0) :
    return x + y + z

print(sum(3,4))
print(sum(3,4,5))
```

### Document 주석
- ''' 로 감싼 주석, 커서를 가져가면 함수 설명이 alt로 나오며 다른 사람이 내가 만든 함수를 사용할 때 참조하라고 넣어준다.

```
def sum(x, y):
    '''
        다큐먼트 주석
    '''
    return x + y
```

### 무명함수 람다식(lambda)
```
lambda 인수, 인수, ... : 실행문 한줄(리턴값)
```

```
sum = lambda x, y : x + y
print(type(sum))                # <class 'function'>
print(sum(3,4))                 # 7


l = [lambda x : x*x, lambda x : x*x*x, lambda x : x*x*x*x]
for a in l :                    # 함수를 하나 꺼내서 전달
    print(a(2))                 # 4 8 16

min = lambda x, y : x if x < y else y 
print(min(4, 9))                # 4
```

## Import
- 임포트를 하는 순간 모듈내에 함수가 실행된다.
```
from a.b.MyFun import abc        # a.b.MyFun 모듈에 있는 항목 중 abc 함수를 쓰겠다.
```
## Package

## Namespace
- __name__ 실행 주체를 담아줌
```
# 모듈내부에서 실행 시 __main__이 저장된다.
print(__name__)                 # __main__

if __name__ == "__main__" :
    abc(0)                      # 모듈 내부에서 함수를 테스트한다.
```

## Class

```
class 클래스명 : 
    def __init__(self, f="banana"):             # 생성자
        self.s = f
    def 메서드명(self, 인자값):         # self : 자기자신의 객체를 가리키는 참조변수 (this)
          # self.s = "banana"             # 전역변수
         print(self.s)                 # 내부에서 접근할 때에는 self를 사용한다.
```

```
class MyCal : 
    def sum(self, x, y):
        self.s = "banana"
        print(x + y) 
    def sub(self, x, y):
        print(x - y)
        print(self.s)

a = MyCal()
# print(a.s)   Error
a.sum(2,3)
a.sub(9,3)
print(a.s)  

5
6
apple
apple
```
### 특수메서드 
```
c1.__str__()                                                              # 객체정보를 문자열로 리턴하는 메서드

def __str__(self):
    return "%s : 속도%skm, 색상:%s"%(self.name, self.speed, self.color)    # 문자열을 return 하는 메서드를 선언해줘야 한다.
```

```
class Card : 
    def __init__(self, k="", n=0):              # 변수들의 초기화
        self.kind = k
        self.number = n 
    def __str__(self):                          # 객체 정보를 출력 시 호출되며 객체를 문자열로 표현한 값을 리턴
        return "[%s, %d]"%(self.kind, self.number)
    def __eq__(self, y):                        # 객체의 인스턴스 변수들을 비교 후 같은지 여부를 리턴
        return self.kind == y.kind and self.number == y.number
    def __neq__(self, y):
        return self.kind != y.kind and self.number != y.number
    def __add__(self, y):
        return Card(self.kind, self.number+y.number)

# c1 = Card()
# c1 = Card(number=7)
# c1 = Card(kine="하트")
c1 = Card("하트", 7)
c2 = Card("하트", 7)
print(c1)                                       # [하트, 7]
print(c2)                                       # c2.__str__()       [하트, 7]

print(c1 == c2)                                 # c1.__eq__(c2)      True
print(c1 != c2)                                 # c1.__neq__(c2)     False
print(c1 + c2)                                  # c1.__add__(c2)     [하트, 14]
```