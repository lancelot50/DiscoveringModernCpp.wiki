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


