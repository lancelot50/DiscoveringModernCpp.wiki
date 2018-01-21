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
### 1.6.2 exceptions
#### 1.6.2.1 Motivation
 예전부터 항상 의문이었던게, 왜 항상 function의 return값으로 예외처리를 하는 경우와 try/catch 같은 exception 처리를 비교하는지 였는데, 이 예제를 읽다가 문득 생각이 들었다.  function의 return value 라는 것은 내가 만들고 다른 사람이 쓸 경우가 생길 수 있는데, 그럼 예외처리를 결국 다른 모듈에게 맡기는 것이 된다.  exception은 이 모듈에서 생긴 예외는 여기서 처리한다 라는 의미에서 더 낫다고 볼 수 있을 것 같다.
#### 1.6.2.2 throwing
 throw는 exception이 발생한 모듈에서 처리하지 않는다는 점은 error code의 반환과 다를바가 없지만, code의 readability가 향상된다.
> 요기 번역 조금 이상한데 나중에 확인