https://docs.microsoft.com/en-us/cpp/cpp/initializers?view=msvc-140

# Initializers
## Kind of Initialization
### 1. Zero initialization
#### Zero initialization 은 암묵적으로(implicitly) 타입으로 변환된 zero value 값을 넣어주는 것이다.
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
### 1. Default Initialization
기본초기화(Default Initialization)는 class, struct 그리고 union 을 위한 초기화로서, default constructor로 초기화되는 것을 말한다.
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
#### 값 초기화(Value initialization)는 아래와 같은 경우에 발생한다
 * 이름있는 값이 빈 중괄호 초기화 될때
 * 익명의 임시 object가 빈 괄호나 중괄호를 사용해서 초기화될 때
 * object가 new keyword 와 함께 빈 괄호나 중괄호로 초기화될 때
#### Value initialization 은 아래와 같은 일을 한다.
 * 적어도 1개의 public 생성자를 가진 클래스는, default 생성자를 부른다
 * 생성자가 없는 non-union classes는, object를 zero-initialized 하고 default 생성자를 부른다
 * array 는 각각 element가 value-initialied
 * 다른 모든 케이스의 변수들은, zero initialied
```cpp
class BaseClass {
private:
    int m_int;
};

int main() {
    BaseClass bc{};     // class is initialized
    BaseClass*  bc2 = new BaseClass();  // class is initialized, m_int value is 0
    int int_arr[3]{};  // value of all members is 0
    int a{};     // value of a is 0
    double b{};  // value of b is 0.00000000000000000
}
```
### Copy initialization
복사 초기화(Copy initialization)는 한 object를 초기화 할 때, 다른 object를 이용하는 것인다.  아래와 같은 경우에 발생한다.
 * 변수가 = ( equal sign) 으로 초기화될 때
 * 인자가 함수로 넘겨질때
 * object 가 함수로부터 리턴될 때
 * exception 이 throw 되거나 caught 될때
 * non-static data member 가 = ( equal sign ) 으로 초기화될때
 * classes, struct, and union member 가 aggregate initialization 동안 copy intialization 으로 초기화 될때. 예로 Aggregate initialization 을 보라

아래 코드는 copy initialization 의 몇가지 예제들이다
```cpp
#include <iostream>
using namespace std;

class MyClass{
public:
    MyClass(int myInt) {}
    void set_int(int myInt) { m_int = myInt; }
    int get_int() const { return m_int; }
private:
    int m_int = 7; // copy initialization of m_int

};
class MyException : public exception{};
int main() {
    int i = 5;              // copy initialization of i
    MyClass mc1{ i };
    MyClass mc2 = mc1;      // copy initialization of mc2 from mc1
    MyClass mc1.set_int(i);    // copy initialization of parameter from i
    int i2 = mc2.get_int(); // copy initialization of i2 from return value of get_int()

    try{
        throw MyException();
    }
    catch (MyException ex){ // copy initialization of ex
        cout << ex.what();
    }
}
```
Copy initialization 은 명시적 생성자를 적용할 수 없다.
```cpp
vector<int> v = 10; // the constructor is explicit; compiler error C2440: cannot convert from 'int' to 'std::vector<int,std::allocator<_Ty>>'
regex r = "a.*b"; // the constructor is explicit; same error
shared_ptr<int> sp = new int(1729); // the constructor is explicit; same error
```
몇가지 케이스에서, class의 copy constructor 가 삭제되거나 접근불가능하다면, copy initialization은 컴파일 오류를 발생한다.
### Direct initialization
Direct initialization 은 비어있지 않은 중괄호와 소괄호를 이용해서 초기화한다.  이것은 copy initialization 과 다르게, 명시적으로 생성자를 적용할 수 있다.  아래 경우에 발생한다.
 * 변수가 비어있지않은 중괄호나 소괄호로 초기화될 때
 * 변수가 new keyword와 비어있지않은 중괄호나 소괄호로 초기화 될때
 * 변수가 static_cast 로 초기화될때
 * 생성자에서, base classes 와 non-static members 가 initializer list 로 초기화 될 때
 * lambda expression 안의 captured variable의 복사본
아래의 코드는 Direct initialization의 몇가지 예제를 보여준다
```cpp
class BaseClass{
public:
    BaseClass(int n) :m_int(n){} // m_int is direct initialized
private:
    int m_int;
};

class DerivedClass : public BaseClass{
public:
    // BaseClass and m_char are direct initialized
    DerivedClass(int n, char c) : BaseClass(n), m_char(c) {}
private:
    char m_char;
};
int main(){
    BaseClass bc1(5);
    DerivedClass dc1{ 1, 'c' };
    BaseClass* bc2 = new BaseClass(7);
    BaseClass bc3 = static_cast<BaseClass>(dc1);

    int a = 1;
    function<int()> func = [a](){  return a + 1; }; // a is direct initialized
    int n = func();
}
```
### List initialization
리스트 초기화(list initialization)는 변수가 중괄호 initializer list 로 초기화될때 발생한다. 중괄호 initializer lists 는 아래와 같은 경우에 사용된다
 * 변수가 초기화될 때
 * class가 new keyword로 초기화 될 때
 * object가 function에서 return 될 때
 * argument 가 함수에 넘겨질 때
 * direct initialization에서 한 argument
 * non-static data member initializer 에서
 * 생성자 initializer list 에서
아래 코드는 리스트 초기화의 몇가지 예시를 보여준다
```cpp
class MyClass {
public:
    MyClass(int myInt, char myChar) {}
private:
    int m_int[]{ 3 };
    char m_char;
};
class MyClassConsumer{
public:
    void set_class(MyClass c) {}
    MyClass get_class() { return MyClass{ 0, '\0' }; }
};
struct MyStruct{
    int my_int;
    char my_char;
    MyClass my_class;
};
int main() {
    MyClass mc1{ 1, 'a' };
    MyClass* mc2 = new MyClass{ 2, 'b' };
    MyClass mc3 = { 3, 'c' };

    MyClassConsumer mcc;
    mcc.set_class(MyClass{ 3, 'c' });
    mcc.set_class({ 4, 'd' });

    MyStruct ms1{ 1, 'a', { 2, 'b' } };
}
```
### Aggregate initialization
Aggregate initialization 은, 아래와 같은 조건을 가진 array 나 class type(때때로 struct or union)을 위한 리스트 초기화의 형태이다
 * private 나 protected member가 없다
 * 명시적으로 defaulted 나 deleted 생성자를 제외하고, 사용자 제공 생성자가 없다.
 * base classes 가 없다
 * 가상 멤버 함수가 없다.
```
Note
Visual Studio 2015 와 그 이전버전에서, aggregate 는 non-static member 일때, 중괄호나 equal initializer 를 가지는 것이 불가능했다. 이 제한은 C++14에 사라졌고, Visual Studio 2017 에 구현되었다.
```
Aggregate initializer는 =(equal sign) 이 있거나 없거나한, 중괄호 초기화 리스트로 구성된다.  예제는 아래와 같다.
```cpp
#include <iostream>
using namespace std;

struct MyAggregate{
    int myInt;
    char myChar;
};

struct MyAggregate2{
    int myInt;
    char myChar = 'Z'; // member-initializer OK in C++14
};

int main() {
    MyAggregate agg1{ 1, 'c' };
    MyAggregate2 agg2{2};
    cout << "agg1: " << agg1.myChar << ": " << agg1.myInt << endl;
    cout << "agg2: " << agg2.myChar << ": " << agg2.myInt << endl;

    int myArr1[]{ 1, 2, 3, 4 };
    int myArr2[3] = { 5, 6, 7 };
    int myArr3[5] = { 8, 9, 10 };

    cout << "myArr1: ";
    for (int i : myArr1){
        cout << i << " ";
    }
    cout << endl;

    cout << "myArr3: ";
    for (auto const &i : myArr3) {
        cout << i << " ";
    }
    cout << endl;
}
```
아래와 같은 출력을 보게 될 것이다.
```cpp
agg1: c: 1
agg2: Z: 2
myArr1: 1 2 3 4
myArr3: 8 9 10 0 0
```
```
important
Aggregate initialization동안 선언되었으나, 명시적으로 초기화되지 않은 array member는 0초기화 된다. 위의 myArr3 처럼.
```
#### initializing unions and structs
만약 유니온이 생성자를 가지고있지않다면, single value로 초기화 할 수 있다(또는 다른 유니온의 인스턴스). 그 값은 첫번째 non-static field 를 초기화하는데 사용된다. 이것은, 첫번째 필드값이 첫번째 필드를 두번째 값이 두번째 필드를 초기화하는, 구조체 초기화와는 다르다. 아래 예제를 보고 비교해보자
```cpp
struct MyStruct {
    int myInt;
    char myChar;
};
union MyUnion {
    int my_int;
    char my_char;
    bool my_bool;
    MyStruct my_struct;
};

int main() {
    MyUnion mu1{ 'a' };  // my_int = 97, my_char = 'a', my_bool = true, {myInt = 97, myChar = '\0'}
    MyUnion mu2{ 1 };   // my_int = 1, my_char = 'x1', my_bool = true, {myInt = 1, myChar = '\0'}
    MyUnion mu3{};      // my_int = 0, my_char = '\0', my_bool = false, {myInt = 0, myChar = '\0'}
    MyUnion mu4 = mu3;  // my_int = 0, my_char = '\0', my_bool = false, {myInt = 0, myChar = '\0'}
    //MyUnion mu5{ 1, 'a', true };  // compiler error: C2078: too many initializers
    //MyUnion mu6 = 'a';            // compiler error: C2440: cannot convert from 'char' to 'MyUnion'
    //MyUnion mu7 = 1;              // compiler error: C2440: cannot convert from 'int' to 'MyUnion'

    MyStruct ms1{ 'a' };            // myInt = 97, myChar = '\0'
    MyStruct ms2{ 1 };              // myInt = 1, myChar = '\0'
    MyStruct ms3{};                 // myInt = 0, myChar = '\0'
    MyStruct ms4{1, 'a'};           // myInt = 1, myChar = 'a'
    MyStruct ms5 = { 2, 'b' };      // myInt = 2, myChar = 'b'
}
```
#### initializing aggregates that contain aggregates
Aggregate type 은 다른 aggregate type을 가질 수 있는데, 예를들어서, array of array, array of struct, 기타 등등 처럼. 이 type들은 아래 예제에서 보는 것과 같이 중첩된 중괄호셋트를 이용해서 초기화된다 
```cpp
struct MyStruct {
    int myInt;
    char myChar;
};
int main() {
    int intArr1[2][2]{{ 1, 2 }, { 3, 4 }};
    int intArr3[2][2] = {1, 2, 3, 4};
    MyStruct structArr[]{ { 1, 'a' }, { 2, 'b' }, {3, 'c'} };
}
```

### Reference initialization
레퍼런스타입은 그 레퍼런스 타입이 파생된 타입이나, 파생된 타입으로 변환될 수 있는 객체로 초기화되어야한다. 예를 들면:
```cpp
// initializing_references.cpp
int iVar;
long lVar;
int main()
{
    long& LongRef1 = lVar;        // No conversion required.
    long& LongRef2 = iVar;        // Error C2440
    const long& LongRef3 = iVar;  // OK
    LongRef1 = 23L;               // Change lVar through a reference.
    LongRef2 = 11L;               // Change iVar through a reference.
    LongRef3 = 11L;               // Error C3892
}
```
레퍼런스를 임시 객체로 초기화하는 유일한 방법은 상수 임시 오브젝트로 초기화하는 것이다. 한번 초기화된 레퍼런스 타입의 변수는 항상 같은 오브젝트를 가리킨다; 다른 오브젝트를 가리키도록 수정할 수 없다.
문법적으로 같음에도 불구하고, 레퍼런스 타입 변수의 초기화와 레퍼런스 타입변수의 대입은 의미론적으로(semantically) 다르다. 앞선 예제에서, iVar와 lVar를 변경하는 할당은 초기화와 유사해보이지만 다른 효과를 가진다.  초기화는 참조타입 변수가 가리키는 오브젝트를 지정하는 것; 할당은 그 reference를 통해 참조되는 오브젝트에 할당하는 것이다.

함수에 참조타입을 넘기는 것과 함수에서 참조타입을 리턴하는 것 둘다 초기화이기때문에, 반환된 참조와 마찬가지로, 함수에 대한 형식인수(formal argument)는 올바르게 초기화됩니다

참조타입 변수는 다음과 같은 경우에만 initializer 없이 선언될 수 있습니다.
* 함수 선언 ( prototypes). 예시:
    ```cpp
    int func( int& );
    ```
* 함수 반환 타입 선언. 예시:
    ```cpp
    int& func( int& );
    ```
* 참조타입 클래스 멤버의 선언. 예시:
    ```cpp
    class c {public:   int& i;};
    ```
* extern처럼 명시적으로지정된 변수 선언
    ```cpp
    extern int& iVal;
    ```
참조타입 변수가 초기화될때, 컴파일러는 객체에 대한 참조를 만드는 것과 참조가 가리키는 임시 오브젝트를 만드는 것 사이의 선택을 위해, 아래에 있는 의사결정 그래프를 사용합니다.

![참조 타입의 초기화를 위한 의사결정 그래프](https://docs.microsoft.com/en-us/cpp/cpp/media/vc38s71.gif?view=msvc-140)
참조 타입의 초기화를 위한 의사결정 그래프

volatile type(declared as volatile typename& identifier)으로의 참조는, 같은 타입의 volatile object또는 volatile로 선언되지 않은 오브젝트로 초기화될 수 있다. 그들은, 그러나, 상수 객체 타입으로 초기화될 수 없다. 유사하게, const type으로의 참조(declared as const typename& indentifier)는 같은 타입의 const 객체(또는 그타입 으로 변환을 가지는 어떤것) 또는, const로 선언되지 않은 객체로 초기화 될 수 있다. 그것들은, 그러나, 그타입의 volatile 객체로는 초기화 될 수 없다.

const 또는 volatile 키워드로 규정되지 않은 참조는 const도 volatile도 아닌 것으로 선언된 객체로만 초기화할 수 있다.

### Initialization of external variables
automatic, static, extern 변수의 선언은 initializer를 포함할 수 있다.  그러나, extern 변수의 선언은 오직 그 변수가 extern으로 선언되지 않은 경우에만 initializer를 포함할 수 있다.