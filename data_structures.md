# Python Data Structures Reference Sheet

## Deque (Double-Ended Queue)
Mutable, ordered sequence optimized for O(1) operations on both ends. Use when you need fast append/pop from both front and back (BFS, sliding window, undo/redo).

**Time: O(1) append/pop both ends, O(n) indexing | Space: O(n)**

```python
from collections import deque

# Pattern: Basic operations
queue = deque([1, 2, 3])
queue.append(4)            # Add to right: [1, 2, 3, 4]
queue.appendleft(0)        # Add to left: [0, 1, 2, 3, 4]
queue.pop()                # Remove from right: [0, 1, 2, 3]
queue.popleft()            # Remove from left: [1, 2, 3]

# Pattern: BFS traversal
from collections import deque

def bfs(root):
    queue = deque([root])
    visited = set([root])
    
    while queue:
        node = queue.popleft()  # O(1) - lists would be O(n)
        process(node)
        
        for neighbor in node.neighbors:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

# Pattern: Sliding window maximum
def sliding_window_max(nums, k):
    dq = deque()  # Store indices
    result = []
    
    for i, num in enumerate(nums):
        # Remove elements outside window
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        
        # Remove smaller elements (they won't be max)
        while dq and nums[dq[-1]] < num:
            dq.pop()
        
        dq.append(i)
        if i >= k - 1:
            result.append(nums[dq[0]])
    
    return result
```

## Lists
Mutable, ordered sequences that allow duplicates. Use for ordered collections that need modification, iteration, or index-based access.

**Time: O(1) append/access, O(n) insert/delete | Space: O(n)**

```python
# Pattern: Basic operations
my_list = [1, 2, 3]
my_list.append(4)          # Add to end: [1, 2, 3, 4]
my_list.insert(0, 0)       # Insert at index: [0, 1, 2, 3, 4]
my_list.pop()              # Remove last: [0, 1, 2, 3]
my_list[0] = 5             # Modify by index: [5, 1, 2, 3]

# Pattern: List comprehension
squares = [x**2 for x in range(10)]
filtered = [x for x in nums if x > 0]

# Pattern: Common operations
my_list.extend([4, 5])     # Add multiple items
my_list.remove(2)          # Remove first occurrence of value
my_list.sort()             # Sort in place
sorted_list = sorted(my_list)  # Return new sorted list
```

## Dictionaries
Mutable key-value mappings with unique keys. Use for fast lookups, counting, grouping, or storing configuration/metadata.

**Time: O(1) average get/set/delete | Space: O(n)**

```python
# Pattern: Basic operations
my_dict = {"a": 1, "b": 2}
my_dict["c"] = 3           # Add/update key
value = my_dict.get("a", default_val)  # Safe get with default
del my_dict["b"]           # Delete key
"a" in my_dict             # Check if key exists

# Pattern: Dict comprehension
squares = {x: x**2 for x in range(10)}
inverted = {v: k for k, v in my_dict.items()}

# Pattern: Common operations
my_dict.keys()             # Get all keys
my_dict.values()           # Get all values
my_dict.items()            # Get (key, value) tuples
my_dict.update({"d": 4})   # Merge another dict
my_dict.setdefault("e", 0) # Set if key doesn't exist

# Pattern: defaultdict for auto-initialization
from collections import defaultdict
counts = defaultdict(int)  # Auto-creates 0 for missing keys
groups = defaultdict(list) # Auto-creates [] for missing keys
```

## Sets
Mutable, unordered collections with unique elements. Use for membership testing, removing duplicates, or mathematical set operations.

**Time: O(1) add/remove/check | Space: O(n)**

```python
# Pattern: Basic operations
my_set = {1, 2, 3}
my_set.add(4)              # Add element
my_set.remove(2)           # Remove (raises error if missing)
my_set.discard(2)          # Remove (no error if missing)
2 in my_set                # Membership test

# Pattern: Set comprehension
squares = {x**2 for x in range(10)}

# Pattern: Set operations (math)
a = {1, 2, 3}
b = {2, 3, 4}
a & b                      # Intersection: {2, 3}
a | b                      # Union: {1, 2, 3, 4}
a - b                      # Difference: {1}
a ^ b                      # Symmetric difference: {1, 4}

# Pattern: Common use cases
unique = set(my_list)      # Remove duplicates
seen = set()               # Track visited items
if item in seen:           # Fast O(1) membership check
    pass
```

## Tuples
Immutable, ordered sequences that allow duplicates. Use for fixed collections, function returns, dict keys, or to signal immutability.

**Time: O(1) access, O(n) search | Space: O(n)**

```python
# Pattern: Basic operations
my_tuple = (1, 2, 3)
x, y, z = my_tuple         # Unpacking
my_tuple[0]                # Access by index
# my_tuple[0] = 5          # ERROR - immutable!

# Pattern: Single element tuple (note the comma)
single = (1,)              # Tuple with one element
not_tuple = (1)            # Just an int in parentheses

# Pattern: Common use cases
def get_coordinates():
    return (x, y)          # Return multiple values

point = (10, 20)
locations = {point: "home"}  # Tuple as dict key (lists can't)

# Pattern: Named tuples for clarity
from collections import namedtuple
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(p.x, p.y)            # Access by name
```

## Common Gotchas

```python
# Gotcha 1: Empty {} is a dict, not a set!
empty_dict = {}            # Dict
empty_set = set()          # Set (must use set())

# Gotcha 2: Generator vs tuple/list/set
generator = (x for x in range(10))  # Generator (lazy)
my_list = [x for x in range(10)]    # List (eager)
my_set = {x for x in range(10)}     # Set (eager)
# Convert generator: list(generator) or set(generator)

# Gotcha 3: Mutable default arguments
def bad_func(my_list=[]):   # DON'T DO THIS
    my_list.append(1)
    return my_list

def good_func(my_list=None):  # DO THIS
    if my_list is None:
        my_list = []
    my_list.append(1)
    return my_list

# Gotcha 4: Shallow vs deep copy
import copy
nested = [[1, 2], [3, 4]]
shallow = nested.copy()    # Top level only
deep = copy.deepcopy(nested)  # Recursive copy

# Gotcha 5: Dict/set require hashable keys
my_dict = {[1, 2]: "value"}  # ERROR - lists aren't hashable
my_dict = {(1, 2): "value"}  # OK - tuples are hashable
```

## When to Use Which

```python
# Use LIST when:
# - Order matters
# - Need index access
# - Allow duplicates
# - Need to modify frequently
scores = [95, 87, 92, 87]

# Use DICT when:
# - Need key-value mapping
# - Fast lookups by key
# - Counting/grouping
counts = {"apple": 5, "banana": 3}

# Use SET when:
# - Only care about membership
# - Need uniqueness
# - Using set operations
visited = {1, 3, 5, 7}

# Use TUPLE when:
# - Immutable data
# - Function returns
# - Dict keys
# - Fixed structure
coordinate = (10, 20)
```