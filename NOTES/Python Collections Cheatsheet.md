## 1. List
```python
a = [1, 2, 3]
b = list("abc")              # ['a', 'b', 'c']
c = list(range(5))           # [0, 1, 2, 3, 4]
d = [0] * 5                  # [0, 0, 0, 0, 0]
e = [x**2 for x in range(5)] # comprehension
```

### Access and slicing
```python
a[0]          # first
a[-1]         # last
a[1:3]        # items 1 and 2
a[:2]         # first two
a[::2]        # every other item
a[::-1]       # reversed copy
a[1:3] = [9]  # slice assignment
```

### Methods
```python
a.append(4)           # add to end
a.extend([5, 6])      # add many (same as a += [5, 6])
a.insert(0, "x")      # insert at index
a.remove("x")         # remove first match (ValueError if missing)
a.pop()               # remove and return last
a.pop(0)              # remove and return index 0 (O(n))
del a[0]              # delete by index
del a[1:3]            # delete a slice
a.clear()
a.index(3)            # position of first match (ValueError if missing)
a.count(3)            # occurrences
a.reverse()           # in place
a.sort()              # in place, returns None
a.sort(key=len, reverse=True)
a.copy()              # shallow copy (same as a[:])
```

### Built-ins that work on lists
```python
len(a); sum(a); min(a); max(a)
sorted(a)                     # new sorted list
sorted(a, key=lambda x: -x)
reversed(a)                   # iterator
any(x > 2 for x in a)
all(x > 0 for x in a)
list(enumerate(a))            # [(0, 1), (1, 2), ...]
list(zip(a, b))
```

---
## 2. Tuple
```python
t = (1, 2, 3)
t = 1, 2, 3          # parentheses optional
single = (1,)        # trailing comma required; (1) is just an int
empty = ()

t[0]; t[-1]; t[1:]   # indexing and slicing work
t.count(2)
t.index(3)           # only two methods
len(t)
t + (4,)             # makes a new tuple
```

### Unpacking
```python
x, y = (1, 2)
a, b = b, a                  # swap
first, *rest = [1, 2, 3, 4]  # first=1, rest=[2, 3, 4]
*init, last = [1, 2, 3]
a, _, c = (1, 2, 3)          # _ = ignore

for i, (name, age) in enumerate(people): ...
```

### Named tuples
```python
from collections import namedtuple
Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
p.x, p[1]

from typing import NamedTuple
class Point(NamedTuple):
    x: int
    y: int = 0
```
Tuples are immutable, but a mutable item inside can still change: `([1], 2)[0].append(3)` works.

---
## 3. Set
```python
s = {1, 2, 3}
s = set([1, 2, 2, 3])        # {1, 2, 3}
s = set("hello")             # {'h', 'e', 'l', 'o'}
s = {x % 3 for x in range(10)}
fs = frozenset([1, 2])       # immutable, hashable
```
Items must be hashable: `{[1, 2]}` raises `TypeError`, but `{(1, 2)}` works.

### Methods
```python
s.add(4)
s.update([5, 6])         # add many
s.remove(4)              # KeyError if missing
s.discard(4)             # no error if missing
s.pop()                  # remove an arbitrary item
s.clear()
s.copy()
3 in s                   # O(1)
```

### Set math
```python
a = {1, 2, 3}
b = {3, 4, 5}

a | b      # union                {1, 2, 3, 4, 5}
a & b      # intersection         {3}
a - b      # difference           {1, 2}
a ^ b      # symmetric difference {1, 2, 4, 5}

a <= b     # subset
a >= b     # superset
a < b      # proper subset
a.isdisjoint(b)

# Method forms accept any iterable:
a.union([9]); a.intersection(b); a.difference(b)
# In-place: |=  &=  -=  ^=
```

### Dedupe
```python
list(set(items))             # removes duplicates, loses order
list(dict.fromkeys(items))   # removes duplicates, keeps order
```

---
## 4. Dict
```
d = {"a": 1, "b": 2}
d = dict(a=1, b=2)
d = dict([("a", 1), ("b", 2)])
d = dict(zip(keys, values))
d = {k: v for k, v in pairs}
d = dict.fromkeys(["a", "b"], 0)   # {'a': 0, 'b': 0}
```
Keys must be hashable (str, int, tuple, frozenset, ...).

### Access
```python
d["a"]                 # KeyError if missing
d.get("a")             # None if missing
d.get("z", 0)          # default if missing
"a" in d               # key membership
len(d)
```

### Modify
```python
d["c"] = 3                    # add or update
d.update({"d": 4, "a": 10})   # merge in
d.update(e=5)
d.setdefault("f", [])         # get, or insert default and return it
d.pop("a")                    # remove and return (KeyError if missing)
d.pop("a", None)              # safe pop
d.popitem()                   # remove and return last inserted pair
del d["b"]
d.clear()
d.copy()                      # shallow copy
```

### Merge (3.9+)
```python
merged = d1 | d2              # right side wins on conflicts
d1 |= d2                      # in place
merged = {**d1, **d2}         # works on older versions too
```

### Iterate
```python
for k in d: ...
for k in d.keys(): ...
for v in d.values(): ...
for k, v in d.items(): ...

list(d)                       # list of keys
sorted(d)                     # sorted keys
sorted(d.items(), key=lambda kv: kv[1], reverse=True)   # sort by value
max(d, key=d.get)             # key with the largest value
```

### Comprehensions and transforms
```python
{k: v * 2 for k, v in d.items()}
{k: v for k, v in d.items() if v > 1}      # filter
{v: k for k, v in d.items()}               # invert
```

### Views support set operations
```python
d1.keys() & d2.keys()         # common keys
d1.keys() - d2.keys()         # keys only in d1
```

### Nested access
```python
d.get("a", {}).get("b")       # safe nested lookup
```

---
## 5. `collections` helpers
```python
from collections import defaultdict, Counter, deque, OrderedDict

# defaultdict: auto-create missing values
groups = defaultdict(list)
groups["a"].append(1)

counts = defaultdict(int)
counts["x"] += 1

# Counter: count items
c = Counter("banana")         # Counter({'a': 3, 'n': 2, 'b': 1})
c.most_common(2)              # [('a', 3), ('n', 2)]
c["a"]; c.update("aa"); c1 + c2

# deque: fast appends/pops at both ends (O(1))
q = deque([1, 2, 3], maxlen=10)
q.append(4); q.appendleft(0)
q.pop(); q.popleft()
q.rotate(1)
```
Use `deque` instead of `list.pop(0)` for queues.

---
## 6. Comprehensions (all four types)
```python
[x * 2 for x in nums if x > 0]              # list
{x * 2 for x in nums}                       # set
{k: v for k, v in pairs}                    # dict
tuple(x * 2 for x in nums)                  # tuple (generator expression inside)
(x * 2 for x in nums)                       # generator, NOT a tuple

[x for row in matrix for x in row]          # flatten (outer loop first)
[a if cond else b for x in nums]            # conditional expression
```

---
## 7. Copying
```python
import copy

b = a              # same object (alias)
b = a.copy()       # shallow copy (also list(a), a[:], dict(d), set(s))
b = copy.deepcopy(a)   # fully independent copy
```

A shallow copy shares nested objects:
```python
a = [[1], [2]]
b = a.copy()
b[0].append(99)    # a is now [[1, 99], [2]]
```

---
## 8. Common patterns
```python
# Count occurrences
counts = {}
for w in words:
    counts[w] = counts.get(w, 0) + 1

# Group by key
from collections import defaultdict
by_len = defaultdict(list)
for w in words:
    by_len[len(w)].append(w)

# Loop with index
for i, x in enumerate(items, start=1): ...

# Loop two lists together
for a, b in zip(list1, list2): ...

# Flatten
flat = [x for sub in nested for x in sub]

# Unique, order preserved
unique = list(dict.fromkeys(items))

# Find common / different items
common = set(a) & set(b)
only_in_a = set(a) - set(b)

# Chunk a list
chunks = [a[i:i + n] for i in range(0, len(a), n)]

# Dict from two lists
dict(zip(keys, values))

# Sort list of dicts
sorted(rows, key=lambda r: r["age"])
sorted(rows, key=lambda r: (r["last"], r["first"]))

# Min/max by attribute
max(rows, key=lambda r: r["score"])
```

---
## 9. Time complexity (average)

|Operation|list|tuple|set|dict|
|---|---|---|---|---|
|Index / key lookup|O(1)|O(1)|n/a|O(1)|
|`x in c`|O(n)|O(n)|O(1)|O(1)|
|Append / add|O(1)|n/a|O(1)|O(1)|
|Insert / delete at front|O(n)|n/a|n/a|n/a|
|Delete by value/key|O(n)|n/a|O(1)|O(1)|
|Iterate|O(n)|O(n)|O(n)|O(n)|
|Sort|O(n log n)|n/a|n/a|n/a|

---
## 10. Gotchas
In these examples, `# 0` marks the wrong way and `# 1` marks the right way.
```python
# 1. Mutable default arguments are shared between calls
def bad(x, items=[]): ...          # 0
def good(x, items=None):           # 1
    items = [] if items is None else items

# 2. Repeating nested lists shares the inner list
grid = [[0] * 3] * 3               # 0  (all rows are the same list)
grid = [[0] * 3 for _ in range(3)] # 1

# 3. Modifying while iterating
for x in a:
    if bad(x): a.remove(x)         # 0  (skips items)
a = [x for x in a if not bad(x)]   # 1

for k in d:
    del d[k]                       # 0  (RuntimeError)
for k in list(d):                  # 1  (iterate over a copy)
    del d[k]

# 4. sort() returns None
a = a.sort()                       # 0  (a is now None)
a.sort()  or  a = sorted(a)        # 1

# 5. Single-item tuple needs a comma
(1)    # int
(1,)   # tuple

# 6. Unhashable keys
d[[1, 2]] = "x"                    # 0  (TypeError)
d[(1, 2)] = "x"                    # 1

# 7. Set order is not guaranteed; don't rely on it
```

---
## 11. Type hints (3.9+)
```python
nums: list[int] = [1, 2]
point: tuple[int, int] = (1, 2)
row: tuple[str, int, float]           # fixed length, mixed types
values: tuple[int, ...]               # variable length, one type
tags: set[str] = {"a"}
ages: dict[str, int] = {"Ann": 30}
nested: dict[str, list[int]] = {}
maybe: dict[str, int] | None = None   # 3.10+

from collections.abc import Sequence, Mapping, Iterable
def f(items: Iterable[int]) -> list[int]: ...   # accept broad types, return concrete
```

---