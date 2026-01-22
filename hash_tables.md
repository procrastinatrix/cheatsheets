# Hash Tables Reference Sheet

## Collision Resolution Strategies
Handle cases where different keys hash to the same index. Chaining uses linked lists at each index, open addressing probes for next available slot.

**Time: O(1) average, O(n) worst | Space: O(n)**

```python
# Pattern: Chaining (Python dict handles this internally)
hash_table = {}
hash_table['key'] = 'value'

# Pattern: Manual implementation with chaining
class HashTable:
    def __init__(self, size=100):
        self.size = size
        self.table = [[] for _ in range(size)]
    
    def _hash(self, key):
        return hash(key) % self.size
    
    def insert(self, key, value):
        index = self._hash(key)
        # Check if key exists and update
        for i, (k, v) in enumerate(self.table[index]):
            if k == key:
                self.table[index][i] = (key, value)
                return
        # Add new key-value pair
        self.table[index].append((key, value))
    
    def get(self, key):
        index = self._hash(key)
        for k, v in self.table[index]:
            if k == key:
                return v
        return None
```

## Frequency Counting Patterns
Count occurrences of elements using a hash map. Common for finding duplicates, most frequent elements, or checking if counts match constraints.

**Time: O(n) | Space: O(n)**

```python
# Pattern: Basic frequency counter
from collections import Counter

def count_frequencies(arr):
    freq = {}
    for item in arr:
        freq[item] = freq.get(item, 0) + 1
    return freq

# Or using Counter
freq = Counter(arr)

# Pattern: Find elements with specific frequency
def find_elements_with_freq(arr, target_freq):
    freq = Counter(arr)
    return [key for key, count in freq.items() if count == target_freq]

# Pattern: Check if two arrays have same frequencies
def same_frequencies(arr1, arr2):
    return Counter(arr1) == Counter(arr2)

# Pattern: Most common elements
def top_k_frequent(nums, k):
    freq = Counter(nums)
    # Returns list of (element, count) tuples
    return [item for item, count in freq.most_common(k)]
```

## Cache/Lookup Usage
Use hash tables for O(1) lookups to avoid repeated computation or nested loops. Store computed values, track seen elements, or map keys to indices.

**Time: O(1) per lookup | Space: O(n)**

```python
# Pattern: Two sum using hash map
def two_sum(nums, target):
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

# Pattern: Check for duplicates within k distance
def contains_nearby_duplicate(nums, k):
    seen = {}  # value -> most recent index
    for i, num in enumerate(nums):
        if num in seen and i - seen[num] <= k:
            return True
        seen[num] = i
    return False

# Pattern: Group anagrams using hash map
def group_anagrams(strs):
    anagrams = {}
    for s in strs:
        # Sort as key (or use tuple of char counts)
        key = ''.join(sorted(s))
        if key not in anagrams:
            anagrams[key] = []
        anagrams[key].append(s)
    return list(anagrams.values())

# Pattern: Index mapping for fast lookup
def build_index(items):
    index = {item: i for i, item in enumerate(items)}
    return index

# Pattern: Set for O(1) membership testing
def has_duplicates(arr):
    seen = set()
    for item in arr:
        if item in seen:
            return True
        seen.add(item)
    return False
```

## LRU Cache Pattern
Implement Least Recently Used cache using hash map + doubly linked list for O(1) get and put operations.

**Time: O(1) get/put | Space: O(capacity)**

```python
# Pattern: LRU Cache implementation
class Node:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}  # key -> node
        self.head = Node()  # Dummy head
        self.tail = Node()  # Dummy tail
        self.head.next = self.tail
        self.tail.prev = self.head
    
    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev
    
    def _add_to_front(self, node):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node
    
    def get(self, key):
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_front(node)
        return node.val
    
    def put(self, key, value):
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self._add_to_front(node)
        self.cache[key] = node
        
        if len(self.cache) > self.capacity:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```