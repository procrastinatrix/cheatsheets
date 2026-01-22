# Sorting/Searching Reference Sheet

## Binary Search
Find elements in sorted arrays in logarithmic time. Keep halving the search space by comparing the middle element.

**Time: O(log n) | Space: O(1)**

```python
# Pattern: Basic binary search
left = 0
right = len(nums) - 1

while left <= right:
    mid = left + (right - left) // 2  # Avoids overflow
    
    if nums[mid] == target:
        return mid
    elif nums[mid] < target:
        left = mid + 1
    else:
        right = mid - 1

return -1  # Not found

# Pattern: Find leftmost/rightmost position
left = 0
right = len(nums)

while left < right:
    mid = left + (right - left) // 2
    
    if condition_met:
        right = mid  # Search left half (for leftmost)
        # or left = mid + 1  # Search right half (for rightmost)
    else:
        left = mid + 1
        # or right = mid

return left
```

## Binary Search on Rotated Array
Search in an array that was sorted then rotated. One half is always sorted, use that to decide which side to search.

**Time: O(log n) | Space: O(1)**

```python
# Pattern: Search in rotated sorted array
left = 0
right = len(nums) - 1

while left <= right:
    mid = left + (right - left) // 2
    
    if nums[mid] == target:
        return mid
    
    # Check which half is sorted
    if nums[left] <= nums[mid]:  # Left half is sorted
        if nums[left] <= target < nums[mid]:
            right = mid - 1  # Target in left half
        else:
            left = mid + 1
    else:  # Right half is sorted
        if nums[mid] < target <= nums[right]:
            left = mid + 1  # Target in right half
        else:
            right = mid - 1

return -1
```

## Quicksort Partition
Rearrange array so elements smaller than pivot are on left, larger on right. Pivot ends up in its final sorted position.

**Time: O(n) per partition | Space: O(1)**

```python
# Pattern: Partition around pivot
def partition(nums, low, high):
    pivot = nums[high]
    i = low - 1  # Index of smaller element
    
    for j in range(low, high):
        if nums[j] <= pivot:
            i += 1
            nums[i], nums[j] = nums[j], nums[i]
    
    nums[i + 1], nums[high] = nums[high], nums[i + 1]
    return i + 1  # Return pivot position
```

## Merge Two Sorted Arrays
Combine two sorted arrays into one sorted array. Use two pointers to compare elements.

**Time: O(n + m) | Space: O(n + m)**

```python
# Pattern: Merge two sorted arrays
i = 0  # Pointer for arr1
j = 0  # Pointer for arr2
result = []

while i < len(arr1) and j < len(arr2):
    if arr1[i] <= arr2[j]:
        result.append(arr1[i])
        i += 1
    else:
        result.append(arr2[j])
        j += 1

# Add remaining elements
result.extend(arr1[i:])
result.extend(arr2[j:])
```

## Counting Sort
Sort by counting occurrences of each value. Only works for integers in a limited range.

**Time: O(n + k) where k is range | Space: O(k)**

```python
# Pattern: Counting sort for small range
max_val = max(nums)
count = [0] * (max_val + 1)

# Count occurrences
for num in nums:
    count[num] += 1

# Rebuild array
index = 0
for num in range(len(count)):
    while count[num] > 0:
        nums[index] = num
        index += 1
        count[num] -= 1
```

## Bucket Sort
Distribute elements into buckets, sort each bucket, then concatenate. Good for uniformly distributed data.

**Time: O(n + k) average | Space: O(n + k)**

```python
# Pattern: Bucket sort
def bucket_sort(nums):
    if not nums:
        return nums
    
    # Create buckets
    min_val, max_val = min(nums), max(nums)
    bucket_count = len(nums)
    bucket_range = (max_val - min_val) / bucket_count
    buckets = [[] for _ in range(bucket_count)]
    
    # Distribute into buckets
    for num in nums:
        index = min(int((num - min_val) / bucket_range), bucket_count - 1)
        buckets[index].append(num)
    
    # Sort each bucket and concatenate
    result = []
    for bucket in buckets:
        result.extend(sorted(bucket))
    
    return result
```