* for : 회수, 범위를 미리 알 경우
* while : 회수, 범위를 미리 모를 경우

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
