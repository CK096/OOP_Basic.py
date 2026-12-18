# Python OOP — Instance Methods vs Class Methods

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

- `self` = 自己的 Object
- `cls` = 自己的 Class

---

## 4. Alternative Constructor（替代构造方法）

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

## 5. Instance Method vs Class Method

| 比较 | Instance Method | Class Method |
|---|---|---|
| Decorator | 不需要 | `@classmethod` |
| 第一个参数 | self | cls |
| 代表 | Object | Class |
| 主要操作 | Instance Attributes | Class Attributes |
| 常见用途 | 修改个人资料 | 修改共同资料 |
| 调用方式 | object.method() | Class.method() |

---

## 6. 重要注意事项

### Instance Attribute 和 Class Attribute

```python
class Employee:

    company = "Google"

    def __init__(self, name):
        self.name = name


emp1 = Employee("Alex")
emp2 = Employee("Mary")

Employee.company = "Microsoft"

print(emp1.company)
print(emp2.company)
```

Output:

```text
Microsoft
Microsoft
```

但是：

```python
emp1.company = "Apple"
```

这会为 emp1 创建自己的 Instance Attribute，遮蔽 Class Attribute。

因此：

```python
print(emp1.company)  # Apple
print(emp2.company)  # Microsoft
```

---

## 7. 本课重点总结

1. Instance Method 使用 `self`，主要操作 Object。
2. Class Method 使用 `cls`，主要操作 Class。
3. `@classmethod` 用来定义 Class Method。
4. Class Method 可以修改 Class Attributes。
5. Class Method 可以作为 Alternative Constructor。
6. `cls()` 可以创建当前 Class 的 Object。

**下一课：Static Method（静态方法）**
