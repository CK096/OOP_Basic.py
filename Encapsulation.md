# Python OOP — Lesson 5: Encapsulation（封装）

## 1. 什么是 Encapsulation？

Encapsulation（封装）是 OOP 的四大核心概念之一。

主要目的是：

- 保护 Object 内部的重要资料。
- 控制外部如何读取资料。
- 控制外部如何修改资料。
- 避免不合理的数据修改。
- 提高代码的安全性和可维护性。

例如，普通情况下：

```python
product1.price = -500
```

外部可以直接修改价格，甚至输入不合理的数值。

使用 Encapsulation，可以把重要资料放在 Class 内部，再通过 Method 或 Property 控制访问和修改。

---

## 2. Public、Protected 和 Private Attributes

Python 有三种常见的 Attribute 命名方式。

### 2.1 Public Attribute（公开属性）

不使用下划线。

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price


product1 = Product("Laptop", 3500)

product1.price = -500
print(product1.price)  # -500
```

特点：

- 可以从 Class 内部访问。
- 可以从外部直接访问。
- 可以直接修改。

### 2.2 Protected Attribute（受保护属性）

使用一个下划线 `_`。

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self._price = price


product1 = Product("Laptop", 3500)

print(product1._price)
```

特点：

- 仍然可以从外部访问。
- `_price` 是一种命名约定。
- 提醒其他程序员：这个 Attribute 属于内部使用，不建议从外部随意修改。

**注意：** 单下划线不会阻止外部访问。

### 2.3 Private Attribute（私有属性）

使用两个下划线 `__`。

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.__price = price


product1 = Product("Laptop", 3500)

# print(product1.__price)
# AttributeError
```

特点：

- 使用双下划线开头。
- 外部不能直接通过原本的属性名称访问。
- Python 会执行 Name Mangling。

### 2.4 Name Mangling（名称改写）

Python 遇到双下划线开头、且不是双下划线结尾的属性名称时，会执行 Name Mangling。

例如：

```python
self.__price
```

会被改写为类似：

```python
self._Product__price
```

因此，理论上仍然可以这样访问：

```python
print(product1._Product__price)
```

但正常情况下不应该这样做。

**注意：** Private Attribute 并不是绝对无法访问。Name Mangling 主要用于避免意外访问和名称冲突。

### 三种 Attribute 比较

| 类型 | 写法 | 外部能否访问 | 主要用途 |
|---|---|---|---|
| Public | `price` | 可以 | 一般资料 |
| Protected | `_price` | 可以 | 提醒内部使用 |
| Private | `__price` | 不能直接通过原名称访问 | 保护内部资料 |

---

## 3. 为什么要使用 Private Attribute？

我们可以通过 Method 控制资料的修改。

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.__price = price

    def change_price(self, new_price):
        if new_price <= 0:
            print("Price must be greater than 0")
        else:
            self.__price = new_price


product1 = Product("Laptop", 3500)

product1.change_price(-500)
# Price must be greater than 0

product1.change_price(4000)

print(product1._Product__price)  # 4000
```

### Encapsulation 的运作方式

不使用 Encapsulation：

```text
外部
  ↓
直接修改 Attribute
  ↓
self.price
```

使用 Encapsulation：

```text
外部
  ↓
调用 Method
  ↓
检查资料是否合法
  ↓
修改 __price
```

这样可以避免外部随意修改重要资料。

---

## 4. Attribute 可以后来才创建

Python 不要求所有 Attribute 都必须在 `__init__()` 里面声明。

`__init__()` 的作用是初始化 Object 创建时需要的属性，而不是规定 Object 以后只能拥有这些属性。

```python
class Product:
    def __init__(self, name, price, stock):
        self.name = name
        self.__price = price
        self.stock = stock


product1 = Product("Laptop", 3500, 10)

product1.price = -400
product1.color = "Black"
product1.brand = "ASUS"

print(product1.price)  # -400
```

此时 Object 可以想象成：

```text
product1
├── name = "Laptop"
├── __price = 3500
├── stock = 10
├── price = -400
├── color = "Black"
└── brand = "ASUS"
```

**注意：**

- `__price` 和 `price` 是两个不同的 Attribute。
- `product1.price = -400` 不会修改 `product1.__price`。
- 新建同名的 `price` 并不会绕过或修改原本的 `__price`。

---

## 5. Getter（读取资料）

Getter 用来读取 Private Attribute。

通常使用 `return`，因为 `return` 可以把资料交给其他代码继续使用。

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    def get_balance(self):
        return self.__balance


account1 = BankAccount(1000)

balance = account1.get_balance()

print(balance)        # 1000
print(balance + 500)  # 1500
```

### print() 和 return 的区别

| print() | return |
|---|---|
| 显示资料 | 返回资料 |
| 不会直接把结果交给调用者 | 可以让其他代码继续使用 |
| 主要用于显示 | 主要用于传递结果 |

---

## 6. Setter（修改资料）

Setter 用来控制 Private Attribute 的修改。

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    def get_balance(self):
        return self.__balance

    def set_balance(self, new_balance):
        if new_balance >= 0:
            self.__balance = new_balance
        else:
            print("Invalid Balance")


account1 = BankAccount(1000)

account1.set_balance(2000)
print(account1.get_balance())  # 2000

account1.set_balance(-500)
# Invalid Balance

print(account1.get_balance())  # 2000
```

因为 `-500` 不符合条件，所以原本的余额不会改变。

---

## 7. @property（属性装饰器）

`@property` 可以让我们使用访问 Attribute 的方式调用 Getter。

不使用 `@property`：

```python
account1.get_balance()
```

使用 `@property`：

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    @property
    def balance(self):
        return self.__balance


account1 = BankAccount(1000)

print(account1.balance)  # 1000
```

不需要使用括号，Python 会自动调用 Getter。

运作过程：

```text
account1.balance
       ↓
调用 balance 的 Getter
       ↓
return self.__balance
```

---

## 8. @property.setter（修改属性）

`@property.setter` 可以让我们使用属性赋值的方式调用 Setter。

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    @property
    def balance(self):
        return self.__balance

    @balance.setter
    def balance(self, new_balance):
        if new_balance >= 0:
            self.__balance = new_balance
        else:
            print("Invalid Balance")


account1 = BankAccount(1000)

print(account1.balance)  # 1000

account1.balance = 2000
print(account1.balance)  # 2000

account1.balance = -500
# Invalid Balance

print(account1.balance)  # 2000
```

### @property 和 @property.setter 的命名规则

```python
@property
def score(self):
    return self.__score

@score.setter
def score(self, new_score):
    self.__score = new_score
```

重点：

- `@property` 建立一个叫 `score` 的 Property。
- `@score.setter` 为同一个 `score` Property 建立修改接口。
- Getter 和 Setter 必须使用相同的属性名称。

`score` 是外部使用的 Property 名称，`__score` 才是真正储存资料的 Private Attribute。

---

## 9. 为什么使用 self.__score，而不是 self.score？

```python
class Student:
    def __init__(self, score):
        self.__score = score

    @property
    def score(self):
        return self.__score

    @score.setter
    def score(self, new_score):
        if 0 <= new_score <= 100:
            self.__score = new_score
        else:
            print("Invalid Score")
```

| 写法 | 意义 |
|---|---|
| `self.__score` | 真正储存资料的 Private Attribute |
| `self.score` | 通过 Property 读取或修改资料的接口 |

### 避免无限递归（Recursion）

Getter 内不要写：

```python
@property
def score(self):
    return self.score
```

因为 `self.score` 会再次调用 Getter，导致无限递归。

Setter 内也不要写：

```python
@score.setter
def score(self, new_score):
    self.score = new_score
```

因为这会再次调用 Setter，同样会造成无限递归。

正确方式：

- Getter：`return self.__score`
- Setter：`self.__score = new_score`

---

## 10. display() 和 __str__()

```python
class Product:
    def __init__(self, name, price, stock):
        self.name = name
        self.__price = price
        self.stock = stock

    def display(self):
        print(
            f"Item : {self.name}\n"
            f"Price : RM {self.__price:.2f}\n"
            f"Stock : {self.stock}"
        )

    def __str__(self):
        return (
            f"Item : {self.name}\n"
            f"Price : RM {self.__price:.2f}\n"
            f"Stock : {self.stock}"
        )


product1 = Product("Laptop", 3500, 10)

product1.display()
print(product1)
```

### display()

需要自己调用：

```python
product1.display()
```

### __str__()

`__str__()` 是 Python 的 Special Method（特殊方法）。

当执行：

```python
print(product1)
```

Python 会自动调用：

```python
product1.__str__()
```

### 为什么 __str__() 要使用 return？

因为 `print(Object)` 需要取得一个 String。

`__str__()` 必须返回 String，不能只使用 `print()` 显示资料。

---

## 11. Encapsulation + Inventory 实战

这个例子把封装与库存管理结合起来。

```python
class Product:
    def __init__(self, name, price, stock):
        self.name = name
        self.__price = price
        self.stock = stock

    def change_price(self, new_price):
        if new_price <= 0:
            print("Price must be greater than 0")
        else:
            self.__price = new_price

    def add_stock(self, amount):
        if amount > 0:
            self.stock += amount
        else:
            print("Invalid Stock Amount")

    def remove_stock(self, amount):
        if amount <= 0:
            return False

        if amount > self.stock:
            return False

        self.stock -= amount
        return True

    def sell(self, amount):
        if self.remove_stock(amount):
            print(f"Sold {amount} {self.name} Success")
        else:
            print("Not Enough Stock or Invalid Amount")

    def __str__(self):
        return (
            f"Item : {self.name}\n"
            f"Price : RM {self.__price:.2f}\n"
            f"Stock : {self.stock}"
        )


product1 = Product("Laptop", 3500, 10)

product1.add_stock(5)
product1.sell(3)

print(product1)
```

### Method 说明

| Method | 功能 |
|---|---|
| `change_price()` | 检查新价格是否合法 |
| `add_stock()` | 增加库存，只允许正数 |
| `remove_stock()` | 检查库存和数量，成功返回 True，否则 False |
| `sell()` | 调用 remove_stock()，处理销售结果 |
| `__str__()` | 控制 print(Object) 的显示内容 |

---

## 12. Encapsulation 最重要的概念总结

### Attribute

1. Public Attribute：直接访问和修改。
2. Protected Attribute：使用单下划线 `_`，属于命名约定。
3. Private Attribute：使用双下划线 `__`，触发 Name Mangling。
4. Name Mangling：例如 `__price` 会改写成 `_Product__price`。

### Getter 和 Setter

1. Getter：读取 Private Attribute，通常使用 `return`。
2. Setter：控制 Private Attribute 的修改。
3. `@property`：让 Getter 像普通 Attribute 一样使用。
4. `@property.setter`：让 Setter 像普通 Attribute 一样使用。
5. Getter 和 Setter 必须使用相同的 Property 名称。
6. Getter 和 Setter 内部应该操作 Private Attribute，避免无限递归。

### Special Method

1. `__str__()`：让 `print(Object)` 显示自定义内容。
2. `__str__()` 必须返回 String。

### 一句话记忆

**Encapsulation（封装）：把重要资料放在 Class 内部，通过 Method 或 Property 控制资料如何被访问和修改。**
