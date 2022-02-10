https://docs.microsoft.com/en-us/cpp/cpp/initializers?view=msvc-140

# Initializers
## Kind of Initialization
### Zero initialization
#### Zero initialization 은 묵시적으로(implicitly) 타입으로 변환된 zero value로 값을 넣어주는 것이다.
* Numeric variables : 0 ( or 0.0 or 0.000, etc.)
* Char variables : '\0'
* Pointers : nullptr
* Arrays, POD classes, structs, and unions have heir members : zero value
#### Zero initialization 이 실행되는 case
* static duration을 가지는 모든 이름있는 변수들.
* value initialization 동안,  empty braces로 초기화된 scalar type 과 POD class type.
* 멤버가 일부만 초기화된 Arrays
    ```cpp
    struct my_struct
    {
        int i;
        char c;
    };
    
    int i0;              // zero-initialized to 0
    int main()
    {
        static float f1;  // zero-initialized to 0.000000000
        double d{};     // zero-initialized to 0.00000000000000000
        int* ptr{};     // initialized to nullptr
        char s_array[3]{'a', 'b'};  // the third char is initialized to '\0'
        int int_array[5] = { 8, 9, 10 };  // the fourth and fifth ints are initialized to 0
        my_struct a_struct{};   // i = 0, c = '\0'
    }
    ```
### Default Initialization
Default Initialization 은 class, struct 그리고 union 을 위한 초기화로서, default constructor로 초기화되는 것을 말한다.
Default constructor는 아래와 같다
1. initialization expression 이 없는경우
1. new 와 함께 불리는 경우
    ```cpp
    MyClass mc1;
    MyClass* mc3 = new MyClass;
    ```
    만약 위와같은 경우 class, struct, or union 이 default contstructor 가 없다면, 컴파일러는 오류를 낸다.

Scalar 변수는 초기화 표현식이 없을 경우 정해지지 않은 값(indeterminated values) 으로 기본 초기화(default initialized) 된다.
```cpp
    int i1;
    float f;
    char c;
```

Array 는 초기화 표현식이 없을 경우 정해지지 않은 값(indeterminated values) 으로 기본 초기화(default initialized) 된다.
```cpp
    int int_arr[3];
```
Array member 가 default constructor 가 없다면, 컴파일러는 오류를 낸다

#### 상수의 기본 초기화
상수는 선언하면서 초기화되어야한다. 그렇지않은경우, 상수라면 컴파일에러를, 기본생성자가 없는 클래스 타입이라면 warning을 출력한다.
```cpp
class MyClass{};
int main() {
    //const int i2;   // compiler error C2734: const object must be initialized if not extern
    //const char c2;  // same error
    const MyClass mc1; // compiler error C4269: 'const automatic data initialized with compiler generated default constructor produces unreliable results
}
```
#### static 변수의 기본 초기화
static 변수는 초기화되지않고 선언되면, 0(암묵적으로 타입변환된)으로 초기화된다
```cpp
class MyClass {
private:
    int m_int;
    char m_char;
};

int main() {
    static int int1;       // 0
    static char char1;     // '\0'
    static bool bool1;   // false
    static MyClass mc1;     // {0, '\0'}
}
```
global static object에 관한 추가정보 [main function and command-line argument](https://docs.microsoft.com/en-us/cpp/cpp/main-function-command-line-args?view=msvc-170)

### Value initialization
#### Value initialization 은 아래와 같은 경우에 발생한다
 *  
#### Value initialization 은 아래와 같은 것을 한다.
 *
 *
 * 
 *
### Copy initialization
### Direct initialization
### List initializiation
### Aggregate initialization
### Reference initialization