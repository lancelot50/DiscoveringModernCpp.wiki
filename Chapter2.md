# Chapter 2 Classses
## 2.1 Program for Universal Meaning Not for Technical Details
## 2.2 Members
### 2.2.1 Member Variables
### 2.2.2 Accessiblity
#### 2.2.2.1 Hiding Details
#### 2.2.2.2 Friends
### 2.2.3 Access Operators
### 2.2.4 The Static Declarator for Classes
### 2.2.5 Member Functions
## 2.3 Setting Values : Constructors and Assignments
### 2.3.1 Constructors
C++은 세가지 특수 생성자를 갖는다.
* Default Constructor
* Copy Constructor
* Move Constructor ( in C++11 and higher )
#### 2.3.1.1 Default Constructor
#### 2.3.1.2 Copy Constructor
    
    class vector
    {
        // ...
        std::unique_ptr<double[]> data;
    }
이것은 메모리를 자동으로 해제할 뿐만 아니라 unique_ptr에서 복사생성자가 삭제되므로 컴파일러는 복사생성자를 자동으로 생성할 수 없다.  이로인해 우리는 사용자 정의 구현을 제공해야만 한다.

#### 2.3.1.3 Conversion and Explicit Constructors
#### 2.3.1.4 Delegation
C++11에 추가.
#### 2.3.1.5 Default Values for Members
C++11에 추가.
멤버변수의 기본값을 선언할 때 정할 수 있는 기능.

### 2.3.2 Assignment