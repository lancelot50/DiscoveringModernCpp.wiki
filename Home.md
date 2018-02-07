Summary of Book "Discovering Modern C++"

***

# Chapter 1 C++ basics
***
## 1.1 Ourt First Program
프로그램 실행후 결과를 볼때 C++11부터 대기할 수 있는 function이 추가되었다.

    #include<chrono>
    #include<thread>
    std::this_thread::sleep_for(std::chrono::seconds(1));
***
## 1.2 Variables
C++11에서는 변수탑입을 추론할 수 있는 auto가 추가됨
### 1.2.1 Constants
### 1.2.2 Literals
C++14에서 0b 또는 0B라는 접두사를 붙이는 2진수 literal을 도입했다.

    int b1= 0 b 11111010; // int b1= 250;

C++14에서는 길이가 긴 literal의 가독성 향상을 위해 (') 로 숫자를 불니할 수 있다.

    long d= 6'546' 687 ' 616' 861 ' 129l;
    unsigned long ulx= 0x139 ' ae3b '2ab0 '94f3;
    int b= 0b101 ' 1001 ' 0011 ' 1010 ' 1101 ' 1010 ' 0001;
    const long double pi= 3.141 ' 592 ' 653'589 ' 793'238 '462l;
### 1.2.3 Non-narrowing Initialization
변수의 범위를 넘어선 초기화를 할 경우 암시적 변환을 통해 초기화를 진행하게 되는데 C++11에서는 명시적으로 그것을 막을 수 있는 방법이 추가되었다.

    int i1= 3.14; // compiles despite narrowing ( our risk)
    int i1n= { 3.14 }; // Narrowing ERROR: fractional part lost

### 1.2.4 Scopes
#### 1.2.4.1 Global Definition
#### 1.2.4.2 Local Definition
#### 1.2.4.3 Hiding
> 요기 매크로 관련해서 번역이 조금 이상한 곳이 있음.

***

## 1.3 Operators
### 1.3.1 Arithmetic Operators
### 1.3.2 Boolean Operators 
### 1.3.3 Bitwise Operators
### 1.3.4 Assignment
### 1.3.5 Program Flow
### 1.3.6 Memory Handling
### 1.3.7 Access Operators
### 1.3.8 Type Handling
C++11 에서 alignof() operator가 추가되었다.
### 1.3.9 Error Handling
### 1.3.10 Overloading
### 1.3.11 Operator Precedence
### 1.3.12 Avoid Side Effects!

***

## 1.4 Expressions and Statements
모든 expression에 ;을 추가하면 statement가 된다
### 1.4.1 Expressions
### 1.4.2 Statements
끝에 ;이 오는 expression을 Statement라고 한다
### 1.4.3 Branching
#### 1.4.3.1 if-Statement
#### 1.4.3.2 Conditional Expression
?: 는 expression 이므로 변수를 초기화하는데 사용할 수 있다.
#### 1.4.3.3 switch Statement
### 1.4.4 Loops
#### 1.4.4.1 while- and do-while-Loops
#### 1.4.4.2 for-Loop
#### 1.4.4.3 Range-Based for-Loop
C++11에 새로 추가됨

    int primes []= {2, 3, 5, 7, 11, 13, 17, 19};
    for (int i : primes)
        std::cout<< i <<" ";

#### 1.4.4.4 Loop Contorl
#### 1.4.4.5 goto

***

## 1.5 Functions
### 1.5.1 Arguments
#### 1.5.1.1 Call by Value
#### 1.5.1.2 Call by Reference
끝에 mutable관련 애매한 번역이 있다.
#### 1.5.1.3 Defaults
### 1.5.2 Returning Results
#### 1.5.2.1 Returning Large Amounts of Data
#### 1.5.2.2 Returning Nothing
### 1.5.3 inlining
### 1.5.4 Overloading
Overloading된 함수를 호출하면 compiler는 overload resolution을 수행한다.
* 1. 인수타입과 정확하게 일치하는 overload가 있는가? 그렇다면 그걸 취한다; 아니라면:
* 2. 변환 후 일치하는 overload가 있는가? 얼마나 많이?
  * 0: Error: No matching function found.
  * 1: Take it.
  * 1개 초과: Error: ambiguous call.



### 1.5.5 main Function
main function 이 끝났을때, 0 ( 또는 < cstdlib >의 EXIT_SUCCESS 매크로)은 성공을 나타내고 다른 모든 값은 실패를 나타낸다.

***

## 1.6 Error handling
### 1.6.1 assertions

    #define NDEBUG
    #include < cassert >
와 같이하면 assert가 비활성화 된다
### 1.6.2 exceptions
#### 1.6.2.1 Motivation
문제가 발생했을때, 즉시 프로그램의 흐름을 중단하고 오류 상황을 알릴 수 있다.
#### 1.6.2.2 Throwing
 throw는 exception이 발생한 모듈에서 처리하지 않는다는 점은 error code의 반환과 다를바가 없지만, code의 readability가 향상된다.
> 요기 번역 조금 이상한데 나중에 확인
#### 1.6.2.3 Catching
#### 1.6.2.4 Who Throws?
C++11 에서 함수가 예외를 던지지 않아야 한다는 걸 지정하는 새로운 지정자를 추가했다.

    double squre_root(double x) noexcept
    {
        ...
    }
만약 지정자를 추가한 곳에서 예외가 발생하면 프로그램을 종료한다.
### 1.6.2 Static Assertions
 compile 과정에서 감지하는 오류를 발생시키는 static_assert가 C++11 에 추가되었다.

***

## 1.7 I/O
### 1.7.1 Standard Output
endl은 개행문자를 생성한다.  \n은 버퍼를 비우지 않는데 반해, endl은 버퍼를 비운다.  파일에 많은 양의 텍스트를 기록할때, 버퍼를 자주 비우면 느려질 수 있다.
### 1.7.2 Standard Input
### 1.7.3 Input/Output with Files
### 1.7.4 Generic Stream Concept
### 1.7.5 Formatting
boolean 값은 기본적으로 0과 1로 출력하지만 true와 false로 표시할 수 있다.

    cout << "pi << 3 is " << (pi < 3) << '\n';
    cout << "pi << 3 is " <<  boolalpha << (pi < 3) << '\n';

### 1.7.6 Dealing with I/O Errors
stream은 예외를 발생시키지 않는데, 그것은 스트림이 예외처리보다 먼저나왔기때문에, 그동안 작성된 소프트웨어와 호환성을 유지하기 위해서이다.

***

## 1.8 Arrays, Pointers, and References
### 1.8.1 Arrays
C++11에서 list initialization은 더 이상 narrowing 할 수 없다.

    int v[]={1.0, 2.0, 3.0};     // C++11에서 오류: narrowing
### 1.8.2 Pointers
C++11에서 포인터 초기화가 추가됨.

    int* ip3 = nullptr;   // C++11 이상
    int* ip4{};           // 이하동문

이전 버전에서는 아래와 같이 했었다.

    int* ip3= 0;     // better not in C++11 and later
    int* ip4= NULL ; // ditto

Pointers serve tow purposes:
 * Referring to objects; and
 * Managing dynamic memory.
### 1.8.3 Smart Pointers
