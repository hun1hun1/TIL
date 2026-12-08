# 클래스와 객체(Classes and Objects)

## 목차

- [클래스와 객체](#클래스와-객체)
  - [클래스](#클래스)
  - [객체와 인스턴스](#객체와-인스턴스)
- [클래스의 정의](#클래스의-정의)
  - [멤버 변수](#멤버-변수)
  - [멤버 함수](#멤버-함수)
  - [접근 지정자](#접근-지정자)
- [객체의 생성과 사용](#객체의-생성과-사용)
  - [객체 생성](#객체-생성)
  - [멤버 접근](#멤버-접근)
  - [서로 다른 객체의 상태](#서로-다른-객체의-상태)
- [생성자](#생성자)
  - [생성자를 이용한 초기화](#생성자를-이용한-초기화)
  - [멤버 초기화 리스트](#멤버-초기화-리스트)
- [객체의 복사](#객체의-복사)
- [포인터와 참조를 통한 객체 사용](#포인터와-참조를-통한-객체-사용)
- [const 멤버 함수](#const-멤버-함수)
- [클래스와 구조체](#클래스와-구조체)
  - [번외: C#의 클래스와 구조체](#번외-c의-클래스와-구조체)
    - [클래스의 대입](#클래스의-대입)
    - [구조체의 대입](#구조체의-대입)
    - [Unity에서의 예시](#unity에서의-예시)
- [게임 개발 예제](#게임-개발-예제)
- [클래스 설계 시 고려할 점](#클래스-설계-시-고려할-점)
- [정리](#정리)

## 클래스와 객체

### 클래스

클래스(Class)는 데이터와 해당 데이터를 다루는 기능을 하나로 묶어 정의하는 사용자 정의 자료형이다.

클래스에는 객체가 가질 수 있는 데이터와 수행할 수 있는 기능을 정의한다.

예를 들어 게임 캐릭터를 나타내는 `Character` 클래스는 다음과 같은 정보를 가질 수 있다.

- 데이터: 이름, 체력, 공격력
- 기능: 공격하기, 피해 받기, 상태 확인하기

클래스는 객체의 자료형을 정의한다. 클래스를 정의한 후에는 해당 자료형을 사용하여 객체를 생성할 수 있다.

### 객체와 인스턴스

객체(Object)는 프로그램에서 생성되어 사용되는 대상이다.

클래스로부터 생성된 객체를 해당 클래스의 **인스턴스(Instance)** 라고 한다.

예를 들어 `Character` 클래스가 있을 때 `player`와 `enemy` 객체를 생성할 수 있다.

```
Character 클래스
    ├── player 객체
    └── enemy 객체
```

두 객체는 같은 클래스의 인스턴스이지만 서로 다른 객체이다. 따라서 각 객체는 자신의 체력과 공격력 등을 별도로 가진다.

## 클래스의 정의

C++에서는 `class` 키워드를 사용하여 클래스를 정의한다.

```cpp
class Character
{
private:
    int health;

public:
    void TakeDamage(int damage)
    {
        health -= damage;
    }
};
```

클래스 정의의 마지막에는 세미콜론(`;`)을 작성해야 한다.

위 코드에서 `health`는 캐릭터의 데이터를 나타내며, `TakeDamage`는 캐릭터가 수행할 수 있는 기능을 나타낸다.

### 멤버 변수

멤버 변수(Member Variable)는 클래스에 선언된 변수이다.

일반적으로 객체의 상태를 저장하는 데 사용한다.

```cpp
class Character
{
private:
    int health;
    int attackPower;
};
```

위 클래스에서 `health`와 `attackPower`는 각각 체력과 공격력을 저장하는 멤버 변수이다.

일반적인 비정적 멤버 변수는 객체마다 별도로 존재한다. 따라서 여러 객체를 생성하면 각 객체는 자신의 `health`와 `attackPower`를 가진다.

### 멤버 함수

멤버 함수(Member Function)는 클래스에 선언된 함수이다.

멤버 함수는 객체의 데이터를 읽거나 변경하고, 객체가 수행할 수 있는 행동을 표현한다.

```cpp
class Character
{
private:
    int health = 100;

public:
    void TakeDamage(int damage)
    {
        health -= damage;
    }

    int GetHealth() const
    {
        return health;
    }
};
```

- `TakeDamage`: 체력을 감소시킨다.
- `GetHealth`: 현재 체력을 반환한다.

멤버 함수는 자신이 호출된 객체의 멤버에 접근할 수 있다.

예를 들어 `player.TakeDamage(10)`을 호출하면 `player`의 체력이 변경된다.

### 접근 지정자

접근 지정자(Access Specifier)는 클래스의 멤버에 접근할 수 있는 범위를 지정한다.

| 접근 지정자 | 접근 범위 |
|---|---|
| `public` | 클래스 외부에서 접근할 수 있다. |
| `private` | 해당 클래스의 멤버 함수와 친구로 지정된 대상 등에서 접근할 수 있다. |
| `protected` | 해당 클래스와 파생 클래스의 멤버 함수 등에서 접근할 수 있다. |

`private` 멤버는 일반적으로 외부에서 직접 접근할 수 없다.

```cpp
class Character
{
private:
    int health = 100;

public:
    int GetHealth() const
    {
        return health;
    }
};
```

위 코드에서는 외부에서 `health`에 직접 접근할 수 없지만, 공개된 `GetHealth` 함수를 통해 체력을 확인할 수 있다.

접근 지정자는 객체의 상태를 관리하고 필요한 기능만 외부에 공개하는 데 사용한다. 구체적인 내용은 캡슐화와 정보 은닉에서 자세히 살펴본다.

## 객체의 생성과 사용

### 객체 생성

클래스를 정의한 후에는 해당 클래스의 객체를 생성할 수 있다.

```cpp
class Character
{
public:
    int health = 100;
};

int main()
{
    Character player;
    Character enemy;

    return 0;
}
```

위 코드에서는 `Character` 클래스의 객체인 `player`와 `enemy`를 생성한다.

두 객체의 `health`는 각각 `100`으로 초기화된다.

### 멤버 접근

객체를 통해 공개 멤버에 접근할 때는 점 연산자(`.`)를 사용한다.

```cpp
player.health = 80;
enemy.health = 50;
```

멤버 함수를 호출할 때도 점 연산자를 사용한다.

```cpp
player.TakeDamage(10);
```

단, 클래스 외부에서는 `private` 멤버에 직접 접근할 수 없다.

```cpp
class Character
{
private:
    int health = 100;
};

int main()
{
    Character player;

    // player.health = 80; // 오류: private 멤버에 접근할 수 없다.

    return 0;
}
```

### 서로 다른 객체의 상태

각 객체는 일반적인 비정적 멤버 변수의 값을 별도로 가진다.

```cpp
#include <iostream>

class Character
{
public:
    int health = 100;
};

int main()
{
    Character player;
    Character enemy;

    player.health = 80;
    enemy.health = 50;

    std::cout << player.health << '\n';
    std::cout << enemy.health << '\n';

    return 0;
}
```

실행 결과는 다음과 같다.

```
80
50
```

`player.health`를 변경해도 `enemy.health`는 변경되지 않는다.

## 생성자

생성자(Constructor)는 객체가 생성될 때 호출되어 객체를 초기화하는 특수한 멤버 함수이다.

생성자는 클래스와 같은 이름을 사용하며 반환형을 작성하지 않는다.

### 생성자를 이용한 초기화

생성자를 사용하면 객체를 생성할 때 필요한 초기값을 전달할 수 있다.

```cpp
#include <string>

class Character
{
private:
    std::string name;
    int health;

public:
    Character(const std::string& characterName, int characterHealth)
        : name(characterName), health(characterHealth)
    {
    }
};

int main()
{
    Character player("Player", 100);
    Character enemy("Enemy", 50);

    return 0;
}
```

`player`와 `enemy`는 각각 전달받은 이름과 체력으로 초기화된다.

생성자에 필요한 인자를 정의하면, 객체를 생성하는 시점에 해당 값을 전달하도록 할 수 있다.

### 멤버 초기화 리스트

멤버 초기화 리스트(Member Initializer List)는 생성자의 매개변수를 사용하여 멤버를 초기화하는 방법 중 하나이다.

```cpp
Character(const std::string& characterName, int characterHealth)
    : name(characterName), health(characterHealth)
{
}
```

위 코드에서 `name`과 `health`는 생성자 본문이 실행되기 전에 각각 초기화된다.

멤버는 초기화 리스트에 작성한 순서가 아니라 **클래스에 선언된 순서**대로 초기화된다. 따라서 혼동을 줄이기 위해 선언 순서와 초기화 리스트의 순서를 일치시키는 것이 좋다.

생성자와 소멸자, 객체의 수명은 이후 문서에서 자세히 살펴본다.

## 객체의 복사

기존 객체를 사용하여 새로운 객체를 생성할 수 있다.

```cpp
#include <iostream>

class Character
{
public:
    int health = 100;
};

int main()
{
    Character player;
    player.health = 80;

    Character copiedPlayer = player;

    copiedPlayer.health = 50;

    std::cout << player.health << '\n';
    std::cout << copiedPlayer.health << '\n';

    return 0;
}
```

실행 결과는 다음과 같다.

```
80
50
```

`copiedPlayer`는 `player`를 복사하여 생성한 별도의 객체이다. 따라서 `copiedPlayer.health`를 변경해도 `player.health`는 변경되지 않는다.

이 예제에서는 정수형 멤버의 값이 복사된다. 하지만 클래스가 포인터나 파일과 같은 자원을 다룬다면, 기본 복사가 의도한 자원 관리 방식에 적합한지 확인해야 한다.

객체의 복사와 자원 관리는 객체의 생성과 소멸을 학습할 때 함께 살펴본다.

## 포인터와 참조를 통한 객체 사용

객체는 이름을 직접 사용하거나, 포인터 또는 참조를 통해 사용할 수 있다.

```cpp
#include <iostream>

class Character
{
public:
    int health = 100;
};

int main()
{
    Character player;

    Character* playerPointer = &player;
    Character& playerReference = player;

    playerPointer->health = 80;
    playerReference.health = 60;

    std::cout << player.health << '\n';

    return 0;
}
```

실행 결과는 다음과 같다.

```
60
```

- `playerPointer`는 `player`의 주소를 저장한다.
- `playerReference`는 `player`를 참조한다.
- 포인터를 통해 멤버에 접근할 때는 화살표 연산자(`->`)를 사용한다.
- 참조를 통해 멤버에 접근할 때는 점 연산자(`.`)를 사용한다.

포인터와 참조는 새로운 `Character` 객체를 복사하여 생성한 것이 아니다. 위 코드에서 두 변수는 모두 기존의 `player` 객체를 가리키거나 참조하므로, 이를 통해 변경한 내용은 `player`에 반영된다.

## const 멤버 함수

멤버 함수 뒤에 `const`를 작성하면 해당 함수를 **const 멤버 함수**로 선언할 수 있다.

```cpp
class Character
{
private:
    int health = 100;

public:
    int GetHealth() const
    {
        return health;
    }
};
```

`GetHealth`는 객체의 체력을 읽어 반환하는 함수이다.

일반적으로 const 멤버 함수에서는 객체의 비정적 멤버를 변경할 수 없다. 다만 `mutable`로 선언된 멤버 등은 예외가 될 수 있다.

`const` 객체에서는 const 멤버 함수를 호출할 수 있다.

```cpp
const Character player;

int health = player.GetHealth();
```

상태를 확인하는 함수에 `const`를 사용하면, 해당 함수가 객체를 변경하지 않는다는 의도를 표현할 수 있다.

## 클래스와 구조체

C++에서는 `class`와 `struct` 모두 멤버 변수, 멤버 함수, 생성자 등을 가질 수 있다.

```cpp
class Character
{
    int health; // 기본 접근 지정자: private
};

struct Position
{
    float x; // 기본 접근 지정자: public
    float y;
};
```

주요 차이는 기본 접근 지정자와 기본 상속 접근 방식이다.

| 구분 | `class` | `struct` |
|---|---|---|
| 기본 멤버 접근 지정자 | `private` | `public` |
| 기본 상속 접근 방식 | `private` 상속 | `public` 상속 |

어느 키워드를 사용할지는 코드의 의도와 프로젝트의 규칙에 따라 결정할 수 있다.

### 번외: C#의 클래스와 구조체

C#에서도 `class`와 `struct`를 사용하여 사용자 정의 형식을 만들 수 있다. 하지만 두 형식은 C++보다 중요한 차이가 있다.

C#의 클래스는 **참조 형식(Reference Type)** 이고, 구조체는 **값 형식(Value Type)** 이다.

| 구분 | 클래스(`class`) | 구조체(`struct`) |
|---|---|---|
| 형식 | 참조 형식 | 값 형식 |
| 변수의 대입 | 객체를 참조하는 값이 복사된다. | 구조체의 값이 복사된다. |
| 상속 | 다른 클래스를 상속할 수 있다. | 다른 클래스나 구조체를 상속할 수 없다. |
| 인터페이스 | 구현할 수 있다. | 구현할 수 있다. |
| `null` | 참조에 `null`을 저장할 수 있다. | 일반적인 구조체 변수에는 `null`을 저장할 수 없다. |

구조체도 인터페이스를 구현할 수 있으며, `Nullable<T>` 또는 `T?`를 사용하면 값이 없는 상태를 표현할 수 있다.

#### 클래스의 대입

클래스 변수를 다른 변수에 대입하면 객체 자체가 복사되는 것이 아니라 **같은 객체를 참조하는 값**이 복사된다.

```csharp
using System;

class Character
{
    public int Health;
}

class Program
{
    static void Main()
    {
        Character player = new Character();
        player.Health = 100;

        Character other = player;
        other.Health = 50;

        Console.WriteLine(player.Health);
        Console.WriteLine(other.Health);
    }
}
```

실행 결과는 다음과 같다.

```
50
50
```

`player`와 `other`는 같은 객체를 참조한다. 따라서 `other.Health`를 변경하면 `player.Health`를 통해서도 변경된 값을 확인할 수 있다.

```
player ──┐
         ├──> Character 객체
other ───┘       Health: 50
```

#### 구조체의 대입

구조체 변수를 다른 변수에 대입하면 구조체의 값이 복사된다.

```csharp
using System;

struct Position
{
    public int X;
    public int Y;
}

class Program
{
    static void Main()
    {
        Position first = new Position();
        first.X = 10;
        first.Y = 20;

        Position second = first;
        second.X = 30;

        Console.WriteLine(first.X);
        Console.WriteLine(second.X);
    }
}
```

실행 결과는 다음과 같다.

```
10
30
```

`second`에는 `first`의 값이 복사된다. 따라서 `second.X`를 변경해도 `first.X`는 변경되지 않는다.

```
first  ──> X: 10, Y: 20

second ──> X: 30, Y: 20
```

단, 구조체의 멤버에 참조 형식이 있다면 그 멤버는 **참조 값이 복사**된다. 이 경우 복사된 두 구조체의 해당 멤버가 같은 객체를 참조할 수 있다.

#### Unity에서의 예시

Unity의 `Vector3`는 구조체이므로 대입할 때 값이 복사된다.

```csharp
using UnityEngine;

public class PositionExample : MonoBehaviour
{
    private void Start()
    {
        Vector3 first = new Vector3(1, 2, 3);
        Vector3 second = first;

        second.x = 10;

        Debug.Log(first);  // (1.00, 2.00, 3.00)
        Debug.Log(second); // (10.00, 2.00, 3.00)
    }
}
```

`second`를 변경해도 `first`의 값은 변경되지 않는다.

C#에서 클래스와 구조체를 구분할 때는 단순히 어떤 이름을 사용했는지보다, **값을 대입하거나 함수에 전달할 때 복사되는 대상이 무엇인지** 확인하는 것이 중요하다.

## 게임 개발 예제

다음은 캐릭터 객체가 다른 캐릭터 객체를 공격하는 예제이다.

```cpp
#include <iostream>
#include <string>

class Character
{
private:
    std::string name;
    int health;
    int attackPower;

public:
    Character(const std::string& characterName, int characterHealth, int characterAttackPower)
        : name(characterName),
          health(characterHealth),
          attackPower(characterAttackPower)
    {
    }

    void Attack(Character& target)
    {
        if (health <= 0)
        {
            std::cout << name << "은(는) 공격할 수 없다.\n";
            return;
        }

        std::cout << name << "의 공격!\n";
        target.TakeDamage(attackPower);
    }

    void TakeDamage(int damage)
    {
        if (health <= 0 || damage <= 0)
        {
            return;
        }

        health -= damage;

        if (health < 0)
        {
            health = 0;
        }

        std::cout << name << "의 남은 체력: " << health << '\n';

        if (health == 0)
        {
            std::cout << name << "이(가) 쓰러졌다.\n";
        }
    }

    void PrintStatus() const
    {
        std::cout << name << " - 체력: " << health
                  << ", 공격력: " << attackPower << '\n';
    }
};

int main()
{
    Character player("플레이어", 100, 30);
    Character enemy("적", 50, 10);

    player.PrintStatus();
    enemy.PrintStatus();

    player.Attack(enemy);
    enemy.Attack(player);
    player.Attack(enemy);
    enemy.Attack(player);

    return 0;
}
```

실행 결과는 다음과 같다.

```text
플레이어 - 체력: 100, 공격력: 30
적 - 체력: 50, 공격력: 10
플레이어의 공격!
적의 남은 체력: 20
적의 공격!
플레이어의 남은 체력: 90
플레이어의 공격!
적의 남은 체력: 0
적이(가) 쓰러졌다.
적은(는) 공격할 수 없다.
```

위 예제에서 확인할 수 있는 내용은 다음과 같다.

1. `Character` 클래스는 이름, 체력, 공격력을 멤버 변수로 가진다.
2. `player`와 `enemy`는 서로 다른 `Character` 객체이다.
3. 생성자는 객체를 생성할 때 각 멤버를 초기화한다.
4. `Attack`은 다른 객체의 `TakeDamage` 함수를 호출한다.
5. `TakeDamage`는 피해를 받은 객체의 체력을 변경한다.
6. `PrintStatus`는 객체의 상태를 확인하는 const 멤버 함수이다.
7. 체력이 0인 캐릭터는 공격할 수 없다.

## 클래스 설계 시 고려할 점

클래스를 만들 때는 관련된 데이터와 기능이 자연스럽게 함께 묶여 있는지 생각해야 한다.

- 클래스가 표현하는 대상과 책임을 명확하게 정한다.
- 객체의 상태를 외부에서 직접 변경해야 하는지 고려한다.
- 생성 시 필요한 값이 적절하게 초기화되도록 한다.
- 상태를 변경하는 함수에서 필요한 조건을 확인한다.
- 다른 객체가 사용해야 하는 기능만 공개한다.
- 클래스가 지나치게 많은 책임을 갖지 않도록 한다.

예를 들어 캐릭터의 체력을 외부에서 자유롭게 변경할 수 있다면, 음수 체력이나 예상하지 못한 상태가 만들어질 수 있다. 체력 변경을 담당하는 함수를 제공하면 필요한 규칙을 한곳에서 관리할 수 있다.

## 정리

- 클래스는 객체가 가질 데이터와 기능을 정의하는 사용자 정의 자료형이다.
- 클래스에서 생성한 객체를 해당 클래스의 인스턴스라고 한다.
- 멤버 변수는 객체의 데이터를, 멤버 함수는 객체의 기능을 표현한다.
- 일반적인 비정적 멤버 변수는 객체마다 별도로 존재한다.
- 접근 지정자는 클래스의 멤버에 접근할 수 있는 범위를 지정한다.
- 생성자는 객체가 생성될 때 필요한 초기화를 수행한다.
- 객체는 직접 사용하거나 포인터와 참조를 통해 사용할 수 있다.
- const 멤버 함수는 일반적으로 객체의 상태를 변경하지 않는 기능을 표현한다.
