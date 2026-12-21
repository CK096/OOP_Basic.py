# Python OOP — Lesson 6, 7, 8

# 1. Inheritance（继承）

## 1.1 什么是 Inheritance？

Inheritance 允许 Child Class（子类）继承 Parent Class（父类）的 Attributes 和 Methods。

主要用途：
- 减少重复代码。
- 重用已经存在的功能。
- 让代码结构更容易维护。
- 让不同 Class 建立层级关系。

基本结构：

```python
class Animal:
    def eat(self):
        print("Animal is eating")


class Dog(Animal):
    pass


dog1 = Dog()
dog1.eat()
```

Output:

```text
Animal is eating
```

解释：

- `Animal` = Parent Class
- `Dog` = Child Class
- `class Dog(Animal)` = Dog 继承 Animal
- `pass` = 暂时不添加任何代码

即使 Dog 没有自己的 `eat()`，也可以使用 Animal 的方法。

## 1.2 Child Class 可以拥有自己的 Methods

Child Class 不只是继承 Parent Class，也可以建立自己的 Attributes 和 Methods。

```python
class Animal:
    def eat(self):
        print("Eating...")


class Dog(Animal):
    def bark(self):
        print("Woof Woof!")


dog1 = Dog()

dog1.eat()
dog1.bark()
```

Output:

```text
Eating...
Woof Woof!
```

Dog 同时拥有：

- Parent Class 的 `eat()`
- 自己的 `bark()`

## 1.3 Child Class 可以拥有自己的 __init__()

如果 Child Class 没有定义自己的 `__init__()`，创建 Object 时会使用继承来的 Constructor。

但是，如果 Child Class 自己定义了 `__init__()`，Python 创建该 Child Object 时就会执行 Child Class 的 Constructor。

例如：

```python
class Animal:
    def __init__(self, name):
        self.name = name


class Dog(Animal):
    def __init__(self, name, breed):
        self.breed = breed


dog1 = Dog("Buddy", "Golden Retriever")

print(dog1.breed)
print(dog1.name)  # AttributeError
```

为什么？

因为 Dog 自己定义了 `__init__()`，但没有初始化 `self.name`。

注意：

Child Class 可以自己初始化 Parent Class 的 Attributes，但通常建议使用 `super()`，避免重复代码。

## 1.4 使用 super().__init__()

`super()` 可以调用 Parent Class 的 Constructor。

```python
class Animal:
    def __init__(self, name):
        self.name = name


class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)
        self.breed = breed


dog1 = Dog("Buddy", "Golden Retriever")

print(dog1.name)
print(dog1.breed)
```

Output:

```text
Buddy
Golden Retriever
```

解释：

```python
super().__init__(name)
```

调用 Parent Class 的 `__init__()`，初始化 `self.name`。

```python
self.breed = breed
```

由 Child Class 自己初始化。

### 为什么推荐 super()？

假设 Parent Class 以后增加更多 Attributes：

```python
class Animal:
    def __init__(self, name, age, color):
        self.name = name
        self.age = age
        self.color = color
```

Child Class 可以直接使用：

```python
class Dog(Animal):
    def __init__(self, name, age, color, breed):
        super().__init__(name, age, color)
        self.breed = breed
```

这样不需要在 Child Class 重复编写 Parent Class 的初始化代码。

注意：`super()` 不是强制要求，而是推荐的代码设计方式。

---

# 2. Method Overriding（方法重写）

## 2.1 什么是 Method Overriding？

当 Child Class 继承 Parent Class 时，可以重新定义一个与 Parent Class 同名的方法。

这样 Child Class 就会使用自己的版本。

例如：

```python
class Animal:
    def speak(self):
        print("Animal makes a sound")


class Dog(Animal):
    def speak(self):
        print("Dog says Woof!")


animal1 = Animal()
dog1 = Dog()

animal1.speak()
dog1.speak()
```

Output:

```text
Animal makes a sound
Dog says Woof!
```

解释：

Animal 原本有 `speak()`。

Dog 也建立了自己的 `speak()`。

因此：

- `animal1.speak()` 使用 Animal 的方法。
- `dog1.speak()` 使用 Dog 自己重写的方法。

这就是 Method Overriding。

## 2.2 如果 Child Class 没有重写 Method？

如果 Child Class 没有自己的方法，Python 会寻找 Parent Class 的方法。

```python
class Animal:
    def speak(self):
        print("Animal makes a sound")


class Cat(Animal):
    pass


cat1 = Cat()
cat1.speak()
```

Output:

```text
Animal makes a sound
```

简单的寻找顺序：

```text
1. 先寻找 Child Class
       ↓
2. 找不到就寻找 Parent Class
       ↓
3. 还是找不到就产生 AttributeError
```

## 2.3 Method Overriding 的实际用途

不同的 Child Class 可以根据自己的需求，重新定义相同的方法。

```python
class Employee:
    def calculate_salary(self):
        return 2000


class Manager(Employee):
    def calculate_salary(self):
        return 5000


class Developer(Employee):
    def calculate_salary(self):
        return 4000


manager = Manager()
developer = Developer()

print(manager.calculate_salary())
print(developer.calculate_salary())
```

Output:

```text
5000
4000
```

不同员工拥有不同的薪水计算方式。

---

# 3. Polymorphism（多态）

Polymorphism 是 OOP 的四大核心概念之一。

意思是：

不同的 Object 可以使用相同的方法名称，但表现出不同的行为。

例如：

```python
class Animal:
    def move(self):
        print("Animal is moving")


class Fish(Animal):
    def move(self):
        print("Fish is swimming")


class Bird(Animal):
    def move(self):
        print("Bird is flying")


animals = [Animal(), Fish(), Bird()]

for animal in animals:
    animal.move()
```

Output:

```text
Animal is moving
Fish is swimming
Bird is flying
```

注意：

虽然 Loop 中全部使用：

```python
animal.move()
```

但是 Python 会根据 Object 的实际类型，执行对应的 `move()`。

这就是 Polymorphism。

### Polymorphism 的好处

- 相同的方法名称可以处理不同类型的 Object。
- 减少重复代码。
- 提高代码的灵活性。
- 更容易扩展新的 Class。

---

# 4. super() 的另一个用途

之前我们使用：

```python
super().__init__()
```

调用 Parent Class 的 Constructor。

但 `super()` 也可以调用 Parent Class 原本的其他 Methods。

## 4.1 在 Method Overriding 中使用 super()

例如：

```python
class Animal:
    def speak(self):
        print("Animal makes a sound")


class Dog(Animal):
    def speak(self):
        super().speak()
        print("Dog says Woof!")


dog1 = Dog()
dog1.speak()
```

Output:

```text
Animal makes a sound
Dog says Woof!
```

解释：

```python
super().speak()
```

调用 Parent Class 的 `speak()`。

然后回到 Child Class，继续执行：

```python
print("Dog says Woof!")
```

执行顺序：

```text
dog1.speak()
      ↓
Dog.speak()
      ↓
super().speak()
      ↓
Animal.speak()
      ↓
回到 Dog.speak()
      ↓
执行 Dog 自己的代码
```

## 4.2 super() 综合例子

```python
class Employee:
    def __init__(self, name):
        self.name = name

    def show_info(self):
        print(f"Employee Name: {self.name}")


class Manager(Employee):
    def __init__(self, name, department):
        super().__init__(name)
        self.department = department

    def show_info(self):
        super().show_info()
        print(f"Department: {self.department}")


manager1 = Manager("Alex", "IT")

manager1.show_info()
```

Output:

```text
Employee Name: Alex
Department: IT
```

这里使用了两个不同用途的 `super()`：

### Constructor

```python
super().__init__(name)
```

调用 Parent Class 的 Constructor。

### Method

```python
super().show_info()
```

调用 Parent Class 的 Method。

---

# 5. Inheritance、Overriding、Polymorphism 比较

| 概念 | 意义 |
|---|---|
| Inheritance | Child Class 继承 Parent Class 的功能 |
| Method Overriding | Child Class 重新定义 Parent Class 的方法 |
| Polymorphism | 不同 Object 使用相同方法名称，表现不同的行为 |
| super() | 调用继承结构中的上一个 Class 的方法 |

---

# 6. 重点总结

## Inheritance

```python
class Dog(Animal):
    pass
```

Dog 继承 Animal。

## Constructor Inheritance

```python
super().__init__(name)
```

调用 Parent Class 的 Constructor。

## Method Overriding

```python
class Dog(Animal):
    def speak(self):
        print("Woof!")
```

Child Class 重写 Parent Class 的方法。

## Polymorphism

```python
for animal in animals:
    animal.move()
```

相同的方法调用，可以根据不同 Object 执行不同的行为。

## super() 调用 Parent Method

```python
super().speak()
```

调用 Parent Class 的原本方法。

---

# 7. 最重要的记忆

1. Inheritance：继承已经存在的代码。
2. Parent Class：提供属性和方法。
3. Child Class：继承父类，也可以建立自己的功能。
4. Method Overriding：重新定义继承来的方法。
5. Polymorphism：相同方法，不同表现。
6. super()：调用继承结构中的上一个 Class 的方法。

**一句话总结：**

Inheritance 让我们重用代码，Method Overriding 让子类改变继承来的行为，Polymorphism 让不同 Object 使用相同接口表现不同的行为，而 super() 让我们继续使用父类的功能。
