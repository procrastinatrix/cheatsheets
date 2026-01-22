**Common Python interview syntax patterns:**

**List/dict/set comprehensions:**
```python
[x*2 for x in range(5)]  # [0, 2, 4, 6, 8]
[x for x in range(10) if x % 2 == 0]  # even numbers
{x: x*2 for x in range(3)}  # {0: 0, 1: 2, 2: 4}
{x % 3 for x in range(10)}  # {0, 1, 2}
```

**Map/filter with lambda:**
```python
list(map(lambda x: x*2, [1,2,3]))  # [2, 4, 6]
list(filter(lambda x: x > 2, [1,2,3,4]))  # [3, 4]
```

**Custom sorting:**
```python
sorted(words, key=len)  # sort by length
sorted(items, key=lambda x: (x[1], x[0]))  # multi-key sort
sorted(nums, reverse=True)  # descending
arr.sort(key=lambda x: -x)  # in-place, descending
```

**Zip/enumerate:**
```python
list(zip([1,2], ['a','b']))  # [(1,'a'), (2,'b')]
for i, val in enumerate(['a','b']):  # (0,'a'), (1,'b')
dict(zip(keys, values))  # create dict from two lists
```

**Slicing:**
```python
arr[2:5]  # indices 2,3,4
arr[:3]  # first 3
arr[-3:]  # last 3
arr[::2]  # every other
arr[::-1]  # reverse
```

**Unpacking:**
```python
a, b = 1, 2  # multiple assignment
a, b = b, a  # swap
first, *rest = [1,2,3,4]  # first=1, rest=[2,3,4]
*start, last = [1,2,3,4]  # start=[1,2,3], last=4
```

**String operations:**
```python
' '.join(['a','b','c'])  # 'a b c'
'a,b,c'.split(',')  # ['a', 'b', 'c']
'  hello  '.strip()  # 'hello'
'hello'.startswith('he')  # True
```

**Dictionary methods:**
```python
d.get('key', default_val)  # safe lookup
d.setdefault('key', []).append(1)  # init if missing
for k, v in d.items():  # iterate pairs
```

**Set operations:**
```python
set1 & set2  # intersection
set1 | set2  # union
set1 - set2  # difference
set1 ^ set2  # symmetric difference (XOR)
```

**any/all:**
```python
any([False, True, False])  # True
all([True, True, False])  # False
```

**Math:**
```python
min/max/sum/abs(iterable)
divmod(17, 5)  # (3, 2)
pow(2, 10)  # 1024
```

**Common patterns:**
```python
# Initialize 2D array
grid = [[0]*cols for _ in range(rows)]

# Counter pattern
from collections import Counter
Counter(arr).most_common(k)

# Default dict grouping
from collections import defaultdict
groups = defaultdict(list)
for item in items:
    groups[item.category].append(item)
```

**Arithmetic operators:**
```python
# Floor division (rounds down)
17 // 5  # 3
-17 // 5  # -4 (rounds DOWN, not toward zero)

# Modulo (remainder)
17 % 5  # 2
-17 % 5  # 3 (always matches sign of divisor)

# Exponentiation
2 ** 10  # 1024
pow(2, 10, 1000)  # (2**10) % 1000 = 24 (efficient for large mods)

# Augmented assignment
x += 1  # x = x + 1
x //= 2  # x = x // 2
x **= 2  # x = x ** 2
```

**Comparison chaining:**
```python
# Instead of: x >= 0 and x < 10
0 <= x < 10  # more Pythonic

1 < 2 < 3  # True
1 < 2 > 0  # True
```

**Logical operators:**
```python
# Short-circuit evaluation
x and y  # returns y if x is truthy, else x
x or y  # returns x if x is truthy, else y
not x  # boolean negation

# Common patterns
result = value or default  # use default if value is falsy
name = name and name.strip()  # call method only if truthy
```

**Walrus operator `:=` (Python 3.8+, assignment in expressions):**
```python
# Instead of:
match = pattern.search(text)
if match:
    print(match.group(1))

# Can write:
if match := pattern.search(text):
    print(match.group(1))

# Useful in list comprehensions
[y for x in data if (y := process(x)) is not None]

# While loops
while (line := file.readline()):
    process(line)
```

**Membership/identity:**
```python
x in [1,2,3]  # True if x present
x not in [1,2,3]  # True if x absent
x is None  # identity check
x is not None
```

**Ternary operator:**
```python
result = value_if_true if condition else value_if_false
max_val = a if a > b else b
sign = 1 if x > 0 else -1 if x < 0 else 0  # chained
```
