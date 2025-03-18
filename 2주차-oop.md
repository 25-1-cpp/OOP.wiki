## 0. 객체지향을 공부하는 목적

### 객체지향의 장점
* 코드 재사용성 (클래스와 객체, 상속 사용)
* 유지보수 (코드의 모듈화, 특정 객체만 수정)
* 확장성 (기존 코드를 변경하지 않고 기능추가, 다형성 활용)
* 캡슐화 (보안성 향상)
* 추상화 (복잡한 시스템 단순화, 핵심적인 기능만 노출)
* 다형성 (같은 인터페이스를 사용하며 서로 다른 방식으로 동작 가능)

c언어는 비객체지향  
c++은 객체지향  

객체지향은 사고이며 방법론이다. 객체지향언어로 객체지향 프로그래밍을 더 쉽게 잘 하기 위해  
또 객체지향언어를 이해하지 않고 생각하지 않으며 프로그래밍 하는것과 아닌것의 차이가 크다

## 1. 객체
객체지향 프로그래밍은 객체간의 상호작용이다.  
객체는 무엇일까?  
프로그래밍에서 객체는 두가지의 구성요소를 갖는다. 
* 정적인 요소 : 상태, 속성, 아는 것, 변수
* 동적인 요소 : 행위, 연산, 메소드, 하는 것

객체는 클래스를 통해 만들어진 실체이다.  
클래스는 일종의 틀이고 틀을 통해 만드것이 객체이다.  
* 클래스 -> 설계도  
* 객체 -> 제품  

객체는 클래스에서 정의한 멤버 변수와 멤버 함수를 모두 갖게 된다.  
객체마다 멤버 변수는 독립적으로 메모리에 할당되고 값이 개별적으로 유지된다.  
멤버 함수는 모든 객체가 공유하게 된다.  

객체를 생성하려면 '클래스 이름' 다음에 '객체 이름'을 적고, 세미콜론으로 끝내면 된다.  

```c++
ClassName objectName;
```
'Dog' 클래스를 기반으로 'myDog' 라는 객체를 만든다면
```c++
Dog myDog;
```
이 코드는 'Dog' 클래스의 인스턴스인 'myDog' 객체를 생성한다.  
'myDog' 객체는 'name'과 'age' 라는 멤버변수를 가지고 'bark'라는 멤버 함수를 사용할 수 있다. 

멤버 변수에 접근하려면 다음과 같이 객체 이름 다음에 점(.)을 찍고, 변수 이름을 적으면 된다.  
```c++

myDog.name = "Puppy";
myDog.age = 1;
```

멤버 함수를 호출하려면, 변수에 접근하는 방법과 동일하게 객체 이름 다음에 점(.)을 찍고, 함수 이름을 적으면 된다.  
```c++

myDog.bark(); // "Bark!"를 출력합니다.
```
이처럼 클래스와 객체를 이해하고 사용하는 것은 C++ 프로그래밍의 기본이며, 효율적이고 체계적인 코드 작성의 핵심이다. 

## 2. 클래스
클래스는 데이터와 함수를 하나의 묶음으로 취급한다고 이해했다.  
클래스는 틀 혹은 설계도라고 생각하고 이 안에는 변수(데이터)와 함수(메서드)가 포함되어있다.  
이 변수와 함수를 멤버라고 하고 멤버의 구성과 하는 행동에 따라 클래스의 형태와 기능이 구현된다.  

예시로 보는것이 이해가 더 쉬울것 같다

```c++
class Classname{
    // 멤버변수
    // 멤버함수
}

```

ClassName은 우리가 정의하는 클래스 이름이다. 
이 안에 들어가는 멤버변수와 멤버 함수는 우리가 원하는대로 정의할 수 있다.  

예시 'Dog' 클래스 정의

```c++
#include <iostream>
using namespace std;

class Dog{
    public:
    // 멤버변수
    string name;
    int age;

    // 멤버함수
    void bark(){
        cout << "Bark!" << endl;
    }

};

```
* 이렇게 'Dog' 클래스를 정의하면 이제 'Dog' 형식의 객체를 만들 수 있다.  
* 이 객체는 'name'과 'bark'라는 함수를 사용할 수 있다.  
* 클래스는 개념이고 정의이며 객체는 클래스의 인스턴스(실체)이다.  
* 객체지향에서 클래스와 객체는 꼭 구분하고 사용해야 한다.  

### 2-1 클래스의 구조

클래스는 멤버변수와 멤버함수로 구성된다  

멤버변수와 함수는 "접근 지시자"에 의해 제어된다.  
멤버들의 접근 권한 설정 가능    
* 'public' : 어떤 곳에서든 접근 가능  
* 'private' : 클래스 내부에서만 접근 가능  
* 'protected' : 클래스 내부와 해당 클래스를 상속받은 자식 클래스에서 접근 가능  

### 2-2 클래스와 객체의 관계

위의 클래스를 기반으로 'myDog'와 'yourDog'라는 두 개의 객체를 만들어 보았다.

```c++
Dog myDog;
Dog yourDog;
```

'myDog'와 'yourDog'는 모두 'Dog' 클래스에 정의된 멤버 변수와 멤버 함수를 가지게 된다.  
따라서 둘 다 'name', 'age' 변수를 가지고, 'bark' 함수를 사용할 수 있다.  

그러나 'myDog'와 'yourDog'는 각각 독립적인 객체이므로,  
각 객체의 'name'과 'age' 변수는 서로 다른 값을 가질 수 있다.  
예를 들어, 'myDog'의 이름은 'Puppy'이고, 'yourDog'의 이름은 'Rex'일 수 있다.  

```c++

#include <iostream>
using namespace std;

class Dog {
public:
    // 멤버 변수
    string name;
    int age;

    // 멤버 함수
    void bark() {
        cout << "Bark!" << endl;
    }
};

int main() { // main 함수 내부에서 실행해야 함
    Dog myDog; // 객체 생성
    Dog yourDog;

    myDog.name = "Puppy"; // 객체 멤버 변수 초기화
    yourDog.name = "Rex";

    myDog.age = 3;
    yourDog.age = 4;

    cout << "Dog's name: " << myDog.name << endl; // 정상 출력
    cout << "Dog's age: " << myDog.age << endl;
    cout << "Dog's name: " << yourDog.name << endl; // 정상 출력
    cout << "Dog's age: " << yourDog.age << endl;
    
    myDog.bark(); // 멍멍!
    yourDog.bark();
    return 0;
}
```
멤버 함수 'bark'는 두 객체가 공유하므로, 각 객체에서 호출할 때 동일한 기능을 수행합니다.

```C++
class Car {
        private string owner;
        private int speed;
        public void SpeedUp() { speed += 10; }
        public void SpeedDown() { speed += 10; }
    }
    class Person {
        Car myCar = new Car();
        public void EnjoyLife() {
            Car c = new Car();
            c.SpeedUp();
            c.SpeedDown();
        }
        public void Drive() {
            myCar.SpeedUp();
        }
    }
    class Program {
        static void Main(string[] args) {
            Person per = new Person();
            per.EnjoyLife();
	   per.Drive();
        }
    }
```