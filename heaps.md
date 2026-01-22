# Heaps Reference Sheet

## Min/Max Heap Operations
Priority queue data structure where parent is smaller (min heap) or larger (max heap) than children. Supports efficient insertion, deletion, and peek of min/max element.

**Time: O(log n) insert/delete, O(1) peek | Space: O(n)**

```python
import heapq

# Pattern: Min heap (Python's heapq is min heap by default)
min_heap = []
heapq.heappush(min_heap, 5)
heapq.heappush(min_heap, 3)
heapq.heappush(min_heap, 7)

smallest = heapq.heappop(min_heap)  # Returns 3
peek = min_heap[0]  # Look at smallest without removing

# Pattern: Max heap (negate values for max heap)
max_heap = []
heapq.heappush(max_heap, -5)
heapq.heappush(max_heap, -3)
heapq.heappush(max_heap, -7)

largest = -heapq.heappop(max_heap)  # Returns 7

# Pattern: Heapify existing list
nums = [3, 1, 4, 1, 5, 9]
heapq.heapify(nums)  # O(n) time to build heap
```

## K-Way Merge
Merge k sorted lists into one sorted list using a min heap. Keep track of the smallest element from each list and always pick the global minimum.

**Time: O(n log k) where n is total elements | Space: O(k)**

```python
# Pattern: Merge k sorted lists
import heapq

def merge_k_lists(lists):
    min_heap = []
    result = []
    
    # Initialize heap with first element from each list
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(min_heap, (lst[0], i, 0))
    
    while min_heap:
        val, list_idx, elem_idx = heapq.heappop(min_heap)
        result.append(val)
        
        # Add next element from same list
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(min_heap, (next_val, list_idx, elem_idx + 1))
    
    return result
```

## Top K Elements
Find the k largest or smallest elements in a collection. Use a min heap of size k for top k largest (or max heap for top k smallest).

**Time: O(n log k) | Space: O(k)**

```python
# Pattern: Top k largest elements
import heapq

def top_k_largest(nums, k):
    # Use min heap of size k
    min_heap = []
    
    for num in nums:
        heapq.heappush(min_heap, num)
        if len(min_heap) > k:
            heapq.heappop(min_heap)  # Remove smallest
    
    return min_heap

# Pattern: Top k smallest elements
def top_k_smallest(nums, k):
    # Use max heap of size k
    max_heap = []
    
    for num in nums:
        heapq.heappush(max_heap, -num)
        if len(max_heap) > k:
            heapq.heappop(max_heap)  # Remove largest
    
    return [-x for x in max_heap]

# Pattern: Kth largest element (one-liner)
def kth_largest(nums, k):
    return heapq.nlargest(k, nums)[-1]
```

## Median Maintenance
Track the median of a stream of numbers using two heaps. Max heap stores smaller half, min heap stores larger half, keeping sizes balanced.

**Time: O(log n) per insertion, O(1) get median | Space: O(n)**

```python
# Pattern: Running median with two heaps
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []  # Max heap (negate values)
        self.large = []  # Min heap
    
    def addNum(self, num):
        # Add to max heap (smaller half)
        heapq.heappush(self.small, -num)
        
        # Balance: largest of small should be <= smallest of large
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        
        # Maintain size: small should have at most 1 more element
        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        
        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)
    
    def findMedian(self):
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2.0
```