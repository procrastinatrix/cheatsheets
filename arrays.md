# Arrays/Strings Reference Sheet

## Two Pointers
Use two markers moving through the array to avoid nested loops. Common for finding pairs, checking palindromes, or removing duplicates.

**Time: O(n) | Space: O(1)**

```python
# Pattern: Two pointers moving toward each other
left = 0
right = len(nums) - 1

while left < right:
    # Check condition with nums[left] and nums[right]
    # Move left pointer right: left += 1
    # Move right pointer left: right -= 1

# Pattern: Two pointers moving in same direction
slow = 0
for fast in range(len(nums)):
    if some_condition:
        # Do work with nums[slow] and nums[fast]
        slow += 1
```

## Sliding Window
Keep track of a chunk of the array and slide it forward one element at a time. Used when you need to check every possible subarray of a certain size or property.

**Time: O(n) | Space: O(1)**

```python
# Pattern: Fixed size window
window_sum = sum(nums[:window_size])

for right in range(window_size, len(nums)):
    left = right - window_size
    window_sum = window_sum - nums[left] + nums[right]
    # Check if this window meets your condition

# Pattern: Variable size window
left = 0
for right in range(len(nums)):
    # Add nums[right] to window
    
    while window_violates_condition:
        # Remove nums[left] from window
        left += 1
    
    # Update answer with current valid window
```

## Prefix Sums
Build an array where each spot stores the sum of all elements up to that point. Makes it fast to calculate the sum between any two positions.

**Time: O(n) build, O(1) query | Space: O(n)**

```python
# Pattern: Build prefix sums
prefix = [0]
for num in nums:
    prefix.append(prefix[-1] + num)

# Query sum from index i to j (inclusive)
range_sum = prefix[j + 1] - prefix[i]
```

## Kadane's Algorithm
Find the largest sum from any consecutive chunk of the array. At each number, decide whether to extend your current subarray or start fresh from this number. If your running total is dragging you down, abandon it and start over.

**Time: O(n) | Space: O(1)**

```python
# Pattern: Track best so far and best ending here
max_ending_here = nums[0]
max_so_far = nums[0]

for num in nums[1:]:
    # Ask: is this number alone better than adding it to what I have?
    max_ending_here = max(num, max_ending_here + num)
    max_so_far = max(max_so_far, max_ending_here)
```