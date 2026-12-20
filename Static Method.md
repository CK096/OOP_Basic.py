# Python OOP — Lesson 4: Static Method

## 1. 什么是 Static Method？

Static Method（静态方法）是定义在 Class 内部的方法。

### 特点

- 使用 `@staticmethod` Decorator。
- 不需要 `self`。
- 不需要 `cls`。
- 不会自动接收 Object 或 Class。
- 适合执行不需要访问 Object 或 Class 属性的独立功能。

### Example

```python
class Calculator:

    @staticmethod
    def add(a, b):
        return a + b


result = Calculator.add(10, 20)

print(result)
```

Output:

```text
30
```

这里的 `add()` 只需要两个数字，不需要知道当前 Object 或 Class 是什么。

---

## 2. 为什么需要 Static Method？

假设我们建立一个 Employee Class：

```python
class Employee:

    company = "Google"

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    @staticmethod
    def is_valid_salary(salary):
        return salary > 0


print(Employee.is_valid_salary(3000))
print(Employee.is_valid_salary(-500))
```

Output:

```text
True
False
```

`is_valid_salary()` 只是检查薪水是否合法。

它不需要：

- `self`：不需要某个 Employee Object。
- `cls`：不需要修改 Employee Class。

因此使用 Static Method 很合适。

---

## 3. 如果不使用 @staticmethod 会怎样？

Example:

```python
class Calculator:

    def add(a, b):
        return a + b
```

通过 Class 调用：

```python
print(Calculator.add(10, 20))
```

可以正常输出：

```text
30
```

但是通过 Object 调用：

```python
calc = Calculator()
calc.add(10, 20)
```

会发生 TypeError。

原因是 Python 会自动把 `calc` 传给第一个参数。

相当于：

```python
Calculator.add(calc, 10, 20)
```

原本只有两个参数，现在却收到三个参数。

### 使用 @staticmethod

```python
class Calculator:

    @staticmethod
    def add(a, b):
        return a + b


calc = Calculator()

print(calc.add(10, 20))
print(Calculator.add(10, 20))
```

两种调用方式都可以正常运行。

因为 Static Method 不会自动接收 Object 或 Class。

---

## 4. 三种 Method 的区别

| 比较 | Instance Method | Class Method | Static Method |
|---|---|---|---|
| Decorator | 不需要 | `@classmethod` | `@staticmethod` |
| 第一个参数 | `self` | `cls` | 不需要 |
| 自动传入 | Object | Class | 无 |
| 主要用途 | 操作 Object | 操作 Class | 独立功能 |
| 常见调用 | `obj.method()` | `Class.method()` | `Class.method()` |

### 记忆方法

- Instance Method：操作个人资料。
- Class Method：操作整个 Class。
- Static Method：执行独立功能。

---

## 5. 三种 Method 综合 Example

```python
class Player:

    game = "Minecraft"
    total_players = 0

    def __init__(self, name, level):
        self.name = name
        self.level = level
        Player.total_players += 1

    # Instance Method
    def level_up(self):
        self.level += 1

    # Class Method
    @classmethod
    def change_game(cls, new_game):
        cls.game = new_game

    # Static Method
    @staticmethod
    def is_valid_level(level):
        return level >= 1

    def show_info(self):
        print(f"Name: {self.name}")
        print(f"Level: {self.level}")
        print(f"Game: {Player.game}")


player1 = Player("Alex", 10)
player2 = Player("John", 20)

player1.level_up()

Player.change_game("Roblox")

print(Player.is_valid_level(10))
print(Player.is_valid_level(-1))

player1.show_info()
player2.show_info()
```

Output:

```text
True
False

Name: Alex
Level: 11
Game: Roblox

Name: John
Level: 20
Game: Roblox
```

### 代码解释

**Instance Method**

```python
def level_up(self):
    self.level += 1
```

修改当前玩家自己的 Level。

**Class Method**

```python
@classmethod
def change_game(cls, new_game):
    cls.game = new_game
```

修改整个 Class 的 Game。

**Static Method**

```python
@staticmethod
def is_valid_level(level):
    return level >= 1
```

检查 Level 是否有效，不需要访问 Object 或 Class 的属性。

---

## 6. 本课重点总结

1. Static Method 使用 `@staticmethod`。
2. Static Method 不需要 `self`。
3. Static Method 不需要 `cls`。
4. Python 不会自动传入 Object 或 Class。
5. Static Method 适合执行独立功能。
6. Static Method 可以通过 Class 或 Object 调用。
7. Instance Method、Class Method 和 Static Method 的用途不同。

**下一课：Encapsulation（封装）**
