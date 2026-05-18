# Python 语法笔记

## 1. 流程控制

### `if / elif / else`

Python 中“否则如果”写作 `elif`。

```python
score = 85
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
else:
    print("C")
```

## 2. 作用域与外部变量

函数内部默认先找局部变量。

- 只读取外部变量：通常可以直接读。
- 修改全局变量：使用 `global`。
- 修改外层函数变量：使用 `nonlocal`。

### 最小示例

```python
x = 0

def f():
    global x
    x += 1

def outer():
    y = 0
    def inner():
        nonlocal y
        y += 1
    inner()
    return y
```

## 3. 列表自定义排序

### 两种排序方式

- `list.sort()`：原地排序，直接修改原列表。
- `sorted()`：返回新列表，不修改原列表。

```python
nums = [5, 2, 9, 1]
nums.sort()
print(nums)  # [1, 2, 5, 9]

nums2 = [5, 2, 9, 1]
new_nums = sorted(nums2)
print(nums2)    # [5, 2, 9, 1]
print(new_nums) # [1, 2, 5, 9]
```

### 按自定义规则排序：`key`

`key` 接收一个函数，告诉 Python“按什么值排序”。

```python
words = ["apple", "kiwi", "banana", "fig"]
words.sort(key=len)  # 按长度升序
print(words)         # ['fig', 'kiwi', 'apple', 'banana']
```

### 多条件排序（很常用）

用元组做 `key`，按顺序比较每个字段。

```python
students = [
    {"name": "Tom", "score": 88},
    {"name": "Amy", "score": 95},
    {"name": "Bob", "score": 88},
]

# 先按 score 升序，再按 name 升序
students.sort(key=lambda s: (s["score"], s["name"]))
print(students)
```

### 降序排序

```python
nums = [5, 2, 9, 1]
nums.sort(reverse=True)
print(nums)  # [9, 5, 2, 1]
```

也可以和 `key` 组合使用：

```python
students.sort(key=lambda s: s["score"], reverse=True)  # 分数降序
```

### 需要“比较函数”时：`cmp_to_key`

Python 3 没有直接的 `cmp` 参数，需要借助 `functools.cmp_to_key`。

```python
from functools import cmp_to_key

def cmp(a, b):
    # 偶数在前；同奇偶时按升序
    if a % 2 != b % 2:
        return -1 if a % 2 == 0 else 1
    return a - b

nums = [5, 2, 9, 1, 8, 4]
nums.sort(key=cmp_to_key(cmp))
print(nums)  # [2, 4, 8, 1, 5, 9]
```

## 4. 速记

- `elif` = else if
- 读外部变量：直接读
- 改全局变量：`global`
- 改外层函数变量：`nonlocal`
- 自定义排序首选：`key=...`

## 列表拷贝
 当一个列表为多层嵌套 简单的copy（）并不能满足 复制要求 应该
 import copy
 b = copy.deepcopy(a)
 a = [[1, [2, 3]], [4, 5]]
 b = copy.deepcopy(a)