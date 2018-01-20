Summary of Book "Discovering Modern C++"

***

# Chapter 1 C++ basics
## 1.1
### 1.5.5 main function
main function 이 끝났을때, 0 ( 또는 < cstdlib >의 EXIT_SUCCESS 매크로)은 성공을 나타내고 다른 모든 값은 실패를 나타낸다.
## 1.6 Error handling
### 1.6.1 assertions
    #define NDEBUG
    #include < cassert >
와 같이하면 assert가 비활성화 된다
