## 5. 캡슐화
캡슐화는 객체의 속성과 메서드를 외부에서 직접 접근 하지 못하도록 보호하는 기법이라고 이해했다.  
이를 통해서 데이터의 무결성을 유지하고, 객체 내부의 구현을 숨겨 유지보수를 쉽게 할 수 있다고 생각한다.  
캡슐화는 크게 두가지 개념을 가지고 있다.  
* 하나의 단위로 묶는 개념  
* 정보 은닉(information hiding)의 개념  

### 5-1 하나의 단위로 묶는 개념  
클래스 내부에 속성과 행동을 한 곳에 모아 놓음으로써 하나의 단위(객체)로 묶어 다른 단위(객체)와 고유하게 구분하는 개념이다.  
예시로 사람과 자동차의 경계가 없는 개념에서 속성(속도, 소유주, 사람 이름, 나이)과 동작(속도 내린다(), 말을 하다(), 속도 올린다(), 운동하다())을 모아두는 것을 뜻한다.  

### 5-2 정보 은닉(information hiding)  
객체의 불필요한 세세한 내용은 객체를 사용하는 사용자에게 노출 시키지 않는 개념이다.  
객체는 속성과 행동으로 이루어지기 때문에 객체 사용자에게 꼭 필요한 것만 공개하여 불필요한 속성과 행동은 감추어 데이터 보호와 무결성 유지가 가능하다.  
예시로 감추고 싶은 속성과 행동은 private를 사용하여 감출 수 있다.  

```c++
class Car {
    // 1. 정보 은닉: private 필드 선언 (외부 직접 접근 불가)
    private string owner;
    private int speed;

    // 2. 속성에 접근하는 메서드 (Getter / Setter)
    public string GetOwner() { return owner; }  // Getter
    public int GetSpeed() { return speed; }     // Getter
    public void SetOwner(string ow) { owner = ow; } // Setter
    public void SetSpeed(int sd) { speed = sd; }    // Setter

    // 3. 캡슐화된 기능: 속도를 증가/감소하는 메서드
    public void SpeedUp() { speed += 10; }
    public void SpeedDown() { speed -= 10; }

    public string Owner {
        get { return owner; }
        set { owner = value; }
    }
    
    public int Speed {
        get { return speed; }
        set { speed = value; }
    }
```  
위에 코드처럼 감추고 싶은 owner과 speed는 private를 이용하여 객체 사용자에게 노출하지 않고 speed up과 speed down만 사용할 수 있다.  

## 6. 다형성  
다형성은 같은 메시지(함수 호출)에 대해서 객체마다 다른 방식으로 반응하는 것이라고 이해했다.  
즉, 부모 클래스의 함수를 호출했을 때, 실제 객체의 타입에 따라 해당하는 함수가 실행되는 것이다.    

예시로 보는 것이 이해가 더 쉬울것 같다.  
  
```c++
// 1. 기본 커피 클래스
class Coffee {
public:
    // 가상 함수 선언 (다형성을 위해 virtual 사용)
    virtual void Taste() {
        cout << "일반 커피맛" << endl;
    }
};

// 2. MochaCoffee 클래스 (Coffee를 상속)
class MochaCoffee : public Coffee {
public:
    void Taste() override {
        cout << "모카 커피맛" << endl;
    }
};

// 3. KenyaCoffee 클래스 (Coffee를 상속)
class KenyaCoffee : public Coffee {
public:
    void Taste() override {
        cout << "케냐 커피맛" << endl;
    }
};

int main() {
    // 4. 다형성 적용: 부모 타입의 포인터 배열을 사용
    Coffee* carr[5] = {
        new MochaCoffee(),
        new KenyaCoffee(),
        new KenyaCoffee(),
        new Coffee(),
        new MochaCoffee()
    };

    // 5. 다형성 활용: 부모 클래스를 통해 자식 클래스의 메서드를 호출
    for (int i = 0; i < 5; i++) {
        carr[i]->Taste();  // 다형성 적용 (가상 함수 호출)
    }
```
  
### 6-1 다형성 구현  
다형성을 구현하기 위해 가상 함수인 virtual을 선언하였다.  
* 여기서 가상 함수는 상속받은 클래스에서 재정의하면, 부모 클래스의 포인터를 통해 호출해도 자식 클래스의 함수가 실행된다.  

### 6-2 다형성 적용  
다형성을 적용하기 위해 Coffee* carr[5] 배열을 선언하여 부모 클래스 타입의 포인터 배열을 사용했다.  
또한 부모 클래스 포인터에 MochaCoffee, KenyaCoffee, Coffee 객체를 생성하여 저장했다.  

### 6-3 다형성 활용  
함수 carr[i]->Taste();가 호출되면 위에서 저장한 객체의 실제 타입에 따라서 적절한 메서드가 실행된다.  

## 7. 메시지  
객체는 다른 객체와 상호 작용(통신, 소통)한다고 한다. 여기서 객체들이 상호 작용하기 위해 사용하는 것이 바로 메세지라고 이해했다.  
예를 들어,  
* 사람(객체)가 자동차(객체)에게 "속도를 올려" 라는 메시지를 보낸다.  
* 그러면 메서드(속도를 올리는)를 호출하여 실제로 자동차(객체)의 속도가 증가하게 된다.  
예시  
```c++
#include <iostream>
using namespace std;

// 자동차 클래스
class Car {
private:
    string owner;
    int speed;
public:
    Car() : owner("Unknown"), speed(0) {} // 기본 생성자

    void SpeedUp() {
        speed += 10;
        cout << "자동차 속도 증가 현재 속도: " << speed << " km/h" << endl;
    }

    void SpeedDown() {
        speed -= 10;
        if (speed < 0) speed = 0;
        cout << "자동차 속도 감소 현재 속도: " << speed << " km/h" << endl;
    }
};

// 사람 클래스
class Person {
private:
    Car myCar; // 멤버 변수로 Car 객체 포함 (연관 관계)
public:
    void EnjoyLife() {
        Car c; // 지역 변수로 Car 객체 생성 (독립적인 객체)
        c.SpeedUp();  // 자동차 속도 증가
        c.SpeedDown(); // 자동차 속도 감소
    }

    void Drive() {
        myCar.SpeedUp(); // 멤버 변수 `myCar`의 속도를 증가
    }
};

int main() {
    Person per; 
    per.EnjoyLife(); // 새로운 자동차 객체를 만들어 속도를 조작
    per.Drive();     // 멤버 자동차 객체를 조작
    return 0;
}
```
### 7-2 메시지 보내기 전  
* 객체(Peerson)가 객체(Car)에게 속도를 올리라는 메시지를 보낸다.  
* 함수 per.EnjoyLife(); 가 실행되면서 속도를 올리라는 메시지이기 때문에 c.SpeedUp이 실행된다.
  
### 7-3 메시지 보내기 후
* 메시지를 받은 Car 클래스에서 메서드(SpeedUP)가 실행된다.  
* 마지막으로 per.Drive();가 실행되면서 my.Car.SpeedUp();을 호출하여 객체(myCar)의 속도를 빠르게 한다.
  
## 8. 인터페이스  
인터페이스란 객체 간의 소통을 돋는 중계자 역할을 하는 것이라고 이해한다.  
즉, 클래스들이 공통적으로 가져야 하는 메소드의 "형식(시그니처)"만 정의하는 것이다.  
### 객체지향에서 인터페이스란?  
* 클래스들이 공통으로 가져야 할 메소드 시그니처의 집합  
* 메소드의 구현(내용)은 제공하지 않고, 형식만 정의  
* 인터페이스를 이용하면 코드의 확장성, 유연성, 다형성이 향상  
* C++에서는 인터페이스를 직접 지원하는 문법은 없음  

  
## 9. 재사용 관점에서의 상속과 조립  
코드를 재사용 할 때는 두 가지 방법이 있다.  

### 9-2 상속  
상속은 부모 클래스의 속성과 메서드를 자식 클래스가 물려받는 것이다.  
그러므로 코드의 중복을 줄일 수 있고, 자식 클래스에서 부모의 메서드를 할 수 있다.  

#### 상속 장점  
* 코드의 재사용성이 높기 때문에 새로운 클래스를 빠르게 만들 수 있다.  
* 기능 확장이 용이하기 때문에 기존 기능을 그대로 사용하면서 새로운 기능을 추가 할 수 있다.  

#### 상속 단점  
* 부모 클래스와 자식 클래스의 강한 결합으로 인해 유지보수가 어렵다. ex) 부모 클래스 변경 시 자식 클래스도 영향을 받는다.  
* 불필요한 메서드 상속 문제가 생길 수가 있다. ex) 부모 클래스의 필요 없는 기능까지 자식 클래스의 상속될 수 있다.  

### 9-3 조립  
새로운 클래스가 다른 클래스의 객체를 멤버 변수로 포함하는 방식이다.  
즉, 기능을 상속받는 대신 객체를 포함하여 기능을 활용한다.  
그러므로 필요한 기능만 선택적으로 포함할 수 있고, 포함된 객체의 내부 구현이 변경되어도, 사용하는 클래스에 미치는 영향이 적다.  

#### 조립 장점  
* 유지보수가 용이하기 때문에 포함된 객체가 변경되어도 다른 클래스에는 영향이 적다.  
* 다형성이 뛰어나기 때문에 다양한 객체를 조합하여서 다양한 설계를 할 수 있다.  
* 필요한 기능만 포함이 가능하기 때문에 불필요한 메서드의 상속 문제를 해결 할 수 있다.  

#### 조립 단점  
* 구현이 조금 더 복잡할 수 있다. ex) 객체를 따로 포함해야 하기 때문에 약간의 추가적인 코드가 필요하다.  
* 객체 간의 관계를 명확하게 설계해야 한다. ex) 조립 방식이 매우 많기 때문에 설계 단계에서 서로 얽히지 않도록 신중하게 해야 한다.
