# 캡슐화와 정보 은닉(Encapsulation)

## 목차

- [캡슐화란?](#캡슐화란)
- [정보 은닉](#정보-은닉)
  - [캡슐화와 정보 은닉의 관계](#캡슐화와-정보-은닉의-관계)
- [접근 지정자](#접근-지정자)
  - [public](#public)
  - [private](#private)
  - [protected](#protected)
- [객체의 상태 보호](#객체의-상태-보호)
  - [외부에서 상태를 직접 변경하는 경우](#외부에서-상태를-직접-변경하는-경우)
  - [공개 함수를 통해 상태를 변경하는 경우](#공개-함수를-통해-상태를-변경하는-경우)
- [불변식](#불변식)
- [공개 인터페이스](#공개-인터페이스)
  - [접근자와 설정자](#접근자와-설정자)
  - [행동을 표현하는 함수](#행동을-표현하는-함수)
- [게임 개발 예제](#게임-개발-예제)
- [캡슐화의 장점과 주의점](#캡슐화의-장점과-주의점)
- [정리](#정리)

## 캡슐화란?

캡슐화(Encapsulation)는 관련된 데이터와 기능을 하나의 단위로 묶고, 외부에서 사용할 수 있는 방법을 정하는 것이다.

C++에서는 클래스를 사용하여 객체의 상태를 나타내는 멤버 변수와 객체의 행동을 나타내는 멤버 함수를 함께 정의할 수 있다.

예를 들어 게임 캐릭터의 체력과 피해 처리 기능은 다음과 같이 하나의 클래스에 묶을 수 있다.

```cpp
class Character
{
private:
    int health = 100;

public:
    void TakeDamage(int damage)
    {
        if (damage <= 0)
        {
            return;
        }

        if (damage >= health)
        {
            health = 0;
        }
        else
        {
            health -= damage;
        }
    }

    int GetHealth() const
    {
        return health;
    }
};
```

`Character`는 체력이라는 상태와 피해를 받는 행동을 함께 가진다.

외부에서는 `health`를 직접 변경할 수 없으며, `TakeDamage`를 통해 피해 처리를 요청할 수 있다. 현재 체력은 `GetHealth`를 통해 확인할 수 있다.

이처럼 객체가 자신의 상태와 관련된 규칙을 관리하도록 구성하는 것이 캡슐화에서 중요하다.

## 정보 은닉

정보 은닉(Information Hiding)은 외부에서 알거나 직접 사용할 필요가 없는 내부 구현을 감추는 것이다.

클래스를 사용하는 쪽에서는 객체가 제공하는 기능과 사용 방법을 알면 된다. 해당 기능을 내부에서 어떤 데이터와 절차로 구현하는지까지 알아야 할 필요는 없다.

예를 들어 캐릭터가 피해를 받는 기능을 사용할 때, 외부에서는 다음과 같이 요청할 수 있다.

```cpp
character.TakeDamage(10);
```

호출하는 쪽에서는 `TakeDamage`의 사용 방법을 알아야 하지만, 체력을 계산하는 내부 코드를 직접 다루지는 않는다.

### 캡슐화와 정보 은닉의 관계

캡슐화와 정보 은닉은 밀접하게 관련되어 있지만 같은 의미는 아니다.

| 구분 | 설명 |
|---|---|
| 캡슐화 | 관련된 데이터와 기능을 하나의 단위로 묶고, 외부에서 사용하는 방법을 정한다. |
| 정보 은닉 | 외부에서 알 필요가 없는 내부 데이터와 구현을 감춘다. |

클래스를 사용하여 데이터와 기능을 묶는 것은 캡슐화의 한 부분이다. 여기에 접근 지정자를 사용하여 내부 구현에 대한 직접 접근을 제한하면 정보 은닉을 적용할 수 있다.

모든 멤버를 `public`으로 선언하더라도 데이터와 기능을 클래스에 묶을 수는 있다. 하지만 외부에서 내부 상태를 자유롭게 변경할 수 있으므로 정보 은닉과 상태 보호는 충분히 이루어지지 않는다.

## 접근 지정자

C++의 접근 지정자(Access Specifier)는 클래스의 멤버에 접근할 수 있는 범위를 정한다.

| 접근 지정자 | 설명 |
|---|---|
| `public` | 클래스 외부에서도 접근할 수 있다. |
| `private` | 클래스의 멤버 함수와 친구로 지정된 대상 등에서 접근할 수 있다. |
| `protected` | 클래스와 파생 클래스의 멤버 함수, 친구로 지정된 대상 등에서 접근할 수 있다. |

C++의 `class`는 접근 지정자를 명시하지 않으면 멤버가 기본적으로 `private`이다.

```cpp
class Example
{
    int value; // private

public:
    void SetValue(int newValue)
    {
        value = newValue;
    }
};
```

### public

`public` 멤버는 클래스 외부에서 접근할 수 있다.

```cpp
class Character
{
public:
    void Attack()
    {
        // 공격 처리
    }
};
```

외부에서는 공개된 `Attack` 함수를 호출할 수 있다.

```cpp
Character player;
player.Attack();
```

`public` 멤버는 다른 코드가 객체를 사용하는 방법인 **공개 인터페이스**의 일부가 된다.

### private

`private` 멤버는 클래스 외부에서 일반적인 방법으로 직접 접근할 수 없다.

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

```cpp
Character player;

// player.health = 50; // 오류: private 멤버에 직접 접근할 수 없다.

int currentHealth = player.GetHealth();
```

`health`는 외부에 직접 공개하지 않지만, `GetHealth`를 통해 현재 값을 확인할 수 있다.

클래스의 멤버 함수와 친구로 지정된 대상은 `private` 멤버에 접근할 수 있다.

### protected

`protected` 멤버는 클래스 외부에서 일반적인 방법으로 직접 접근할 수 없지만, 해당 클래스와 파생 클래스의 멤버 함수 등에서 접근할 수 있다.

```cpp
class Character
{
protected:
    int level = 1;
};

class Player : public Character
{
public:
    void LevelUp()
    {
        ++level;
    }
};
```

위 예제에서 `Player`는 `Character`를 상속받으므로 자신의 멤버 함수에서 `level`에 접근할 수 있다.

다만 파생 클래스가 기반 클래스의 내부 데이터에 직접 의존하면, 기반 클래스의 구현을 변경할 때 파생 클래스도 함께 수정해야 할 수 있다. 따라서 파생 클래스에 필요한 멤버만 `protected`로 공개하는 것이 좋다.

상속과 접근 제어는 이후 상속 문서에서 자세히 살펴본다.

## 객체의 상태 보호

객체의 상태는 프로그램이 정한 규칙에 맞게 변경되어야 한다.

예를 들어 캐릭터의 체력에 다음과 같은 규칙이 있다고 하자.

- 체력은 0보다 작을 수 없다.
- 체력은 최대 체력을 초과할 수 없다.
- 피해량과 회복량은 양수여야 한다.

### 외부에서 상태를 직접 변경하는 경우

체력을 `public`으로 선언하면 외부에서 자유롭게 값을 변경할 수 있다.

```cpp
class Character
{
public:
    int health = 100;
};

int main()
{
    Character player;

    player.health = -50;

    return 0;
}
```

위 코드에서는 체력에 음수를 저장할 수 있다.

체력 값을 변경하는 코드가 여러 곳에 존재한다면, 모든 위치에서 규칙을 빠짐없이 확인해야 한다. 규칙이 변경될 때도 관련된 코드를 찾아 수정해야 한다.

### 공개 함수를 통해 상태를 변경하는 경우

체력을 `private`으로 선언하고 공개 함수를 통해 상태를 변경하도록 만들 수 있다.

```cpp
class Character
{
private:
    int health = 100;

public:
    void TakeDamage(int damage)
    {
        if (damage <= 0)
        {
            return;
        }

        if (damage >= health)
        {
            health = 0;
        }
        else
        {
            health -= damage;
        }
    }

    int GetHealth() const
    {
        return health;
    }
};
```

```cpp
Character player;

player.TakeDamage(30);
player.TakeDamage(100);

// player.health = -50; // 오류: private 멤버에 직접 접근할 수 없다.
```

외부에서는 `TakeDamage`를 통해 피해 처리를 요청한다. 체력이 0보다 작아지지 않도록 하는 규칙은 `Character` 내부에서 관리한다.

상태를 변경하는 규칙을 객체 내부에 모으면, 해당 규칙을 확인하고 수정하기 쉬워진다.

## 불변식

불변식(Invariant)은 객체가 유효한 상태일 때 계속 만족해야 하는 조건이다.

예를 들어 최대 체력이 100인 캐릭터의 현재 체력은 다음 조건을 만족할 수 있다.

```
0 <= 현재 체력 <= 최대 체력
```

객체가 생성된 직후와 공개 함수를 통한 작업이 완료된 후에도 이 조건이 유지되어야 한다.

예를 들어 다음과 같은 상황에서 체력의 불변식을 확인해야 한다.

- 캐릭터를 생성할 때
- 피해를 받을 때
- 체력을 회복할 때
- 최대 체력이 변경될 때

멤버 변수를 `private`으로 선언하는 것만으로 불변식이 자동으로 유지되는 것은 아니다. 생성자와 멤버 함수에서도 규칙을 지키도록 구현해야 한다.

## 공개 인터페이스

공개 인터페이스(Public Interface)는 외부에서 객체를 사용하기 위해 접근할 수 있는 기능과 사용 방법이다.

예를 들어 체력을 관리하는 캐릭터 객체는 다음과 같은 기능을 외부에 제공할 수 있다.

```cpp
void TakeDamage(int damage);
void Heal(int amount);
int GetHealth() const;
```

외부에서는 이러한 함수를 이용하여 피해를 입히거나 체력을 회복하고, 현재 체력을 확인할 수 있다.

인터페이스를 설계할 때는 다음을 고려한다.

- 외부에서 어떤 작업을 요청할 수 있는가?
- 각 함수의 입력으로 어떤 값이 허용되는가?
- 함수가 호출된 후 객체의 상태는 어떻게 달라지는가?
- 호출하는 쪽에서 어떤 결과를 확인할 수 있는가?

### 접근자와 설정자

접근자(Getter)는 객체의 데이터를 확인하기 위한 함수이다.

설정자(Setter)는 객체의 데이터를 변경하기 위한 함수이다.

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

    void SetHealth(int newHealth)
    {
        if (newHealth < 0)
        {
            health = 0;
        }
        else if (newHealth > 100)
        {
            health = 100;
        }
        else
        {
            health = newHealth;
        }
    }
};
```

`SetHealth`는 입력값을 0부터 100 사이로 제한하므로, 외부에서 잘못된 체력 값을 그대로 저장하는 것을 막을 수 있다.

그러나 모든 멤버 변수에 접근자와 설정자를 무조건 제공해야 하는 것은 아니다. 설정자를 통해 어떤 값이든 자유롭게 변경할 수 있다면, 멤버 변수를 직접 공개한 것과 비슷하게 외부 코드가 내부 상태에 의존할 수 있다.

객체를 사용하는 쪽에서 실제로 필요한 기능을 먼저 생각하고, 필요한 경우에만 접근자나 설정자를 제공하는 것이 좋다.

### 행동을 표현하는 함수

상황에 따라 단순히 값을 설정하는 함수보다 객체의 행동을 나타내는 함수가 더 적절할 수 있다.

예를 들어 체력을 변경하는 대신 다음과 같이 피해와 회복을 요청할 수 있다.

```cpp
player.TakeDamage(20);
player.Heal(10);
```

이 방식은 호출 코드에서 어떤 일이 일어나는지 표현한다. 또한 피해와 회복에 서로 다른 규칙이 필요할 때 각 함수에서 해당 규칙을 관리할 수 있다.

단, `SetHealth`가 항상 잘못된 것은 아니다. 객체의 용도와 필요한 규칙에 따라 적절한 인터페이스를 선택해야 한다.

## 게임 개발 예제

다음은 캐릭터의 체력을 관리하는 예제이다.

캐릭터는 다음 규칙을 가진다.

- 최대 체력은 1 이상이다.
- 현재 체력은 0 이상, 최대 체력 이하이다.
- 피해량과 회복량이 0 이하이면 상태를 변경하지 않는다.
- 체력이 0인 상태에서는 이 예제의 `Heal` 함수로 회복할 수 없다.

```cpp
#include <iostream>
#include <string>

class Character
{
private:
    std::string name;
    int maxHealth;
    int health;

public:
    Character(const std::string& characterName, int initialMaxHealth)
        : name(characterName),
          maxHealth(initialMaxHealth > 0 ? initialMaxHealth : 1),
          health(maxHealth)
    {
    }

    void TakeDamage(int damage)
    {
        if (damage <= 0 || health == 0)
        {
            return;
        }

        if (damage >= health)
        {
            health = 0;
        }
        else
        {
            health -= damage;
        }

        std::cout << name << "의 남은 체력: "
                  << health << '/' << maxHealth << '\n';

        if (health == 0)
        {
            std::cout << name << "이(가) 쓰러졌다.\n";
        }
    }

    void Heal(int amount)
    {
        if (amount <= 0 || health == 0)
        {
            return;
        }

        int missingHealth = maxHealth - health;

        if (amount >= missingHealth)
        {
            health = maxHealth;
        }
        else
        {
            health += amount;
        }

        std::cout << name << "의 회복 후 체력: "
                  << health << '/' << maxHealth << '\n';
    }

    int GetHealth() const
    {
        return health;
    }

    int GetMaxHealth() const
    {
        return maxHealth;
    }
};

int main()
{
    Character player("플레이어", 100);

    player.TakeDamage(30);
    player.Heal(20);
    player.Heal(50);
    player.TakeDamage(150);
    player.Heal(10);

    std::cout << "최종 체력: "
              << player.GetHealth() << '/'
              << player.GetMaxHealth() << '\n';

    return 0;
}
```

실행 결과는 다음과 같다.

```
플레이어의 남은 체력: 70/100
플레이어의 회복 후 체력: 90/100
플레이어의 회복 후 체력: 100/100
플레이어의 남은 체력: 0/100
플레이어이(가) 쓰러졌다.
최종 체력: 0/100
```

위 예제에서 확인할 수 있는 내용은 다음과 같다.

1. `name`, `maxHealth`, `health`는 외부에서 직접 변경할 수 없다.
2. 생성자는 최대 체력이 1 이상이 되도록 초기화한다.
3. `TakeDamage`는 현재 체력이 0보다 작아지지 않도록 처리한다.
4. `Heal`은 현재 체력이 최대 체력을 초과하지 않도록 처리한다.
5. 체력이 0인 경우에는 `Heal`을 호출해도 회복되지 않는다.
6. 외부에서는 공개된 함수를 통해 작업을 요청하고 체력을 확인한다.

체력이 0일 때 회복할 수 없는 조건은 이 예제에서 정한 규칙이다. 게임에 부활 기능이 필요하다면 별도의 기능과 규칙을 설계할 수 있다.

## 캡슐화의 장점과 주의점

캡슐화를 적용하면 객체가 자신의 상태와 관련된 규칙을 관리할 수 있다.

| 장점 | 설명 |
|---|---|
| 상태 보호 | 외부에서 객체의 상태를 임의로 변경하는 것을 제한할 수 있다. |
| 규칙의 집중 | 상태를 변경하는 규칙을 객체 내부에서 관리할 수 있다. |
| 사용 방법의 명확화 | 공개된 함수를 통해 객체가 제공하는 기능을 파악할 수 있다. |
| 구현 변경의 용이성 | 공개 인터페이스의 동작을 유지한다면, 이를 사용하는 코드를 수정하지 않고 내부 구현을 변경할 수 있는 경우가 많다. |

캡슐화를 적용할 때는 다음 사항도 고려해야 한다.

- `private`을 사용하더라도 멤버 함수에서 규칙을 지키지 않으면 잘못된 상태가 만들어질 수 있다.
- 모든 데이터에 접근자와 설정자를 만드는 것이 항상 좋은 설계는 아니다.
- 외부에서 필요한 기능까지 감추면 객체를 사용하기 어려워질 수 있다.
- 공개 인터페이스의 사용 방법과 동작이 바뀌면 해당 객체를 사용하는 코드도 수정해야 할 수 있다.

## 정리

- 캡슐화는 관련된 데이터와 기능을 묶고, 외부에서 사용할 수 있는 방법을 정하는 것이다.
- 정보 은닉은 외부에서 알 필요가 없는 내부 데이터와 구현을 감추는 것이다.
- 접근 지정자를 사용하여 클래스 멤버에 접근할 수 있는 범위를 정할 수 있다.
- 객체는 공개 함수를 통해 상태 변경을 관리하고 필요한 규칙을 적용할 수 있다.
- 불변식은 객체가 유효한 상태일 때 계속 만족해야 하는 조건이다.
- 접근자와 설정자는 필요한 경우에 제공하며, 객체의 행동을 표현하는 함수가 더 적절할 수도 있다.
- `private` 선언만으로 상태가 자동으로 보호되는 것은 아니며, 생성자와 멤버 함수에서도 규칙을 지켜야 한다.
