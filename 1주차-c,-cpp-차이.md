1. 기본 개념

구분 | C 언어 | C++
-- | -- | --
프로그래밍 패러다임 | 절차지향(Procedural) | 객체지향(Object-Oriented) + 절차지향
확장성 | 비교적 제한적 | 상속, 다형성 등 강력한 확장 기능 제공
코드 재사용성 | 함수 중심의 코드 재사용 | 클래스 및 템플릿을 이용한 코드 재사용

2. 문법적 차이

구분 | C 언어 | C++
-- | -- | --
변수 선언 위치 | 함수 상단에서만 선언 가능 | 코드 어디서든 선언 가능
함수 오버로딩 | 지원하지 않음 | 지원
네임스페이스 | 없음 | namespace 사용 가능
참조(Reference) | 없음 | 참조(Reference) 타입 지원
템플릿 | 없음 | template 지원
예외 처리 | setjmp 및 longjmp 사용 | try-catch 블록 사용

```c++
#include <iostream>

using namespace std;

int main()
{
    // 배열 선언 및 초기화
    int arr[4] = { 10, 20, 30, 40};
    int* p = &arr[0];
    
    cout << "size : " << sizeof(int) << endl;
    cout << arr[0] << "," << *p << endl;
    cout << arr[1] << endl;
    cout << arr[2] << endl;
    cout << arr[3] << endl;

    return 0;
}
```


p는 arr[0]의 주소를 가리키며, *p를 통해 첫 번째 요소의 값을 참조할 수 있습니다. C에서는 printf를 사용해야 하지만, C++에서는 cout을 사용하여 출력을 수행합니다.

3. 메모리 관리

구분 | C 언어 | C++
-- | -- | --
동적 할당 | malloc(), free() 사용 | new, delete 사용
스마트 포인터 | 없음 | unique_ptr, shared_ptr 등 제공



4. 객체지향 프로그래밍 지원

구분 | C 언어 | C++
-- | -- | --
클래스(Class) | 없음 | 지원
캡슐화(Encapsulation) | struct를 통해 가능하나 제한적 | class 및 private, public, protected 지원
상속(Inheritance) | 없음 | 지원
다형성(Polymorphism) | 없음 | 지원 (가상 함수)

5. 표준 라이브러리

구분 | C 언어 | C++
-- | -- | --
표준 입출력 | stdio.h 사용 | iostream 사용
표준 라이브러리 | stdlib.h, string.h 등 C 표준 라이브러리 사용 | STL(Standard Template Library) 지원


6. 컴파일러 및 호환성

구분 | C 언어 | C++
-- | -- | --
컴파일러 | GCC, Clang, MSVC 등 | C++ 컴파일러에서 C 코드 실행 가능 (단, 일부 차이 존재)
코드 호환성 | C++에서 일부 제한된 형태로 C 코드 실행 가능 | C++의 일부 기능은 C에서 실행 불가능

7. 결과

C 언어는 절차지향적인 프로그래밍에 적합하며, 저수준 시스템 프로그래밍 및 임베디드 시스템에서 널리 사용됩니다. 반면, C++은 객체지향 프로그래밍을 지원하며, 게임 개발, 고성능 애플리케이션 및 대규모 소프트웨어 개발에 적합합니다.
