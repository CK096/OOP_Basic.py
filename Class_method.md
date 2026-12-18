# Python OOP — Lesson 3
# Instance Methods vs Class Methods

## 1. Instance Method（实例方法）

Instance Method 主要用于操作 Object 自己的属性（Instance Attributes）。

### 特点
- 第一个参数是 `self`。
- `self` 代表当前 Object。
- 可以读取和修改 Instance Attributes。
- 不需要使用 Decorator。

### Example

```python
class Student:

    def __init__(self, name, score):
        self.name = name
        self.score = score

    def show_info(self):
        print(self.name, self.score)

    def increase_score(self, amount):
        self.score += amount


student1 = Student("Alex", 80)
student2 = Student("Mary", 90)

student1.increase_score(5)

student1.show_info()
student2.show_info()
```

Output:

```text
Alex 85
Mary 90
```

---

## 2. Class Method（类方法）

Class Method 主要用于操作 Class 本身，例如修改 Class Attributes。

### 特点
- 使用 `@classmethod` Decorator。
- 第一个参数是 `cls`。
- `cls` 代表当前 Class。
- 可以读取和修改 Class Attributes。
- 通常通过 Class 名称调用。

### Example

```python
class Student:

    school = "ABC School"

    @classmethod
    def change_school(cls, new_school):
        cls.school = new_school


student1 = Student()
student2 = Student()

Student.change_school("XYZ School")

print(student1.school)
print(student2.school)
```

Output:

```text
XYZ School
XYZ School
```

因为修改的是 Class Attribute，所以没有同名 Instance Attribute 的 Object 都会读取新的值。

---

## 3. self vs cls

| 比较 | self | cls |
|---|---|---|
| 代表 | 当前 Object | 当前 Class |
| 用于 | Instance Method | Class Method |
| 参数自动传入 | 是 | 是 |
| 常见用途 | 操作实例属性 | 操作类属性 |

记忆方法：

- `self` = 当前 Object
- `cls` = 当前 Class

---

## 4. Class Attribute 的访问方式

Class Attribute 可以通过三种方式访问。

### A. 使用 Class Name

```python
class Player:
    game = "Minecraft"

print(Player.game)
```

Output:

```text
Minecraft
```

`Player.game` 代表直接访问 Player Class 的 Class Attribute。

### B. 使用 cls

```python
class Player:

    game = "Minecraft"

    @classmethod
    def change_game(cls, new_game):
        cls.game = new_game


Player.change_game("Roblox")

print(Player.game)
```

Output:

```text
Roblox
```

`cls` 代表当前 Class。

在 Class Method 中，推荐使用 `cls.attribute` 访问或修改 Class Attribute。

### C. 使用 self

```python
class Player:

    game = "Minecraft"

    def show_game(self):
        print(self.game)


player1 = Player()
player1.show_game()
```

Output:

```text
Minecraft
```

`self.game` 会先寻找 Object 自己的 Instance Attribute。

如果找不到，才会寻找 Class Attribute。

### 三种方式比较

| 写法 | 意义 |
|---|---|
| `Player.game` | 直接访问 Player Class 的属性 |
| `cls.game` | 通过当前 Class 访问属性 |
| `self.game` | 先找当前 Object，再找 Class Attribute |

---

## 5. 在 __init__() 中使用 Class Attribute

当我们在 `__init__()` 或 Instance Method 中，需要明确访问 Class Attribute 时，可以使用 `ClassName.attribute`。

### Example

```python
class Player:

    game = "Minecraft"
    total_player = 0

    def __init__(self, name, level):
        self.name = name
        self.level = level

        Player.total_player += 1

    def show_info(self):
        print(f"Game: {Player.game}")


player1 = Player("Alex", 10)
player2 = Player("John", 20)

player1.show_info()

print(Player.total_player)
```

Output:

```text
Game: Minecraft
2
```

### 解释

```python
Player.total_player += 1
```

访问 Player Class 的 `total_player`，并将它增加 1。

每创建一个 Object，`__init__()` 就会执行一次，因此玩家数量会增加。

```python
Player.game
```

读取 Player Class 的 `game`。

### 为什么不能直接写变量名称？

```python
total_player += 1
```

Python 不会因为代码位于 Player Class 内，就自动把 `total_player` 当成 Class Attribute。

在这里应该明确写：

```python
Player.total_player += 1
```

**记忆重点：**

需要明确访问 Class Attribute 时，可以使用：

- `ClassName.attribute`
- `cls.attribute`

不要把 Class Attribute 当成普通局部变量直接使用。

---

## 6. Alternative Constructor（替代构造方法）

Class Method 还有一个常见用途，就是创建 Object。

它可以提供不同的方式来创建 Object。

### Example

```python
class Student:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    @classmethod
    def from_string(cls, data):
        name, age = data.split(",")
        return cls(name, int(age))


student1 = Student.from_string("Alex,20")

print(student1.name)
print(student1.age)
```

Output:

```text
Alex
20
```

### 解释

```python
name, age = data.split(",")
```

将字符串拆分成两个资料。

```python
return cls(name, int(age))
```

使用当前 Class 创建新的 Object。

相当于：

```python
return Student(name, int(age))
```

### 为什么使用 cls，而不是直接写 Student？

因为 `cls` 更灵活。

当其他 Class 继承 Student 时，`cls()` 可以自动使用实际调用的子 Class 创建 Object。

---

## 7. Instance Method vs Class Method

| 比较 | Instance Method | Class Method |
|---|---|---|
| Decorator | 不需要 | `@classmethod` |
| 第一个参数 | self | cls |
| 代表 | Object | Class |
| 主要操作 | Instance Attributes | Class Attributes |
| 常见用途 | 修改个人资料 | 修改共同资料 |
| 调用方式 | object.method() | Class.method() |

---

## 8. Attribute Shadowing（属性遮蔽）

当 Object 建立了一个与 Class Attribute 同名的 Instance Attribute，就会遮蔽 Class Attribute。

### Example

```python
class Player:

    game = "Minecraft"


player1 = Player()
player2 = Player()

player1.game = "Roblox"

print(player1.game)
print(player2.game)
print(Player.game)
```

Output:

```text
Roblox
Minecraft
Minecraft
```

原因：

```python
player1.game = "Roblox"
```

这会为 player1 创建自己的 Instance Attribute，不会修改 Class Attribute。

---

## 9. 本课重点总结

1. Instance Method 使用 `self`，主要操作 Object。
2. Class Method 使用 `cls`，主要操作 Class。
3. `@classmethod` 用来定义 Class Method。
4. Class Method 可以修改 Class Attributes。
5. Class Method 可以作为 Alternative Constructor。
6. `cls()` 可以创建当前 Class 的 Object。
7. `ClassName.attribute` 可以明确访问 Class Attribute。
8. `self.attribute` 会先寻找 Instance Attribute，再寻找 Class Attribute。
9. `cls.attribute` 用于在 Class Method 中访问当前 Class 的属性。
10. Attribute Shadowing 会让 Instance Attribute 遮蔽同名 Class Attribute。

**下一课：Static Method（静态方法）**
