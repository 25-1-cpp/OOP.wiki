ㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇ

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