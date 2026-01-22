# Linked Lists Reference Sheet

## Fast/Slow Pointer (Floyd's Cycle Detection)
Use two pointers moving at different speeds to detect cycles or find the middle of a list. The slow pointer moves one step at a time while fast moves two steps.

**Time: O(n) | Space: O(1)**

```python
# Pattern: Detect if cycle exists
slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    
    if slow == fast:
        # Cycle detected
        return True

return False

# Pattern: Find middle of list
slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

# slow is now at the middle
```

## Reversal Patterns
Reverse links between nodes by tracking previous, current, and next pointers. Can reverse entire list, first N nodes, or a section between positions.

**Time: O(n) | Space: O(1)**

```python
# Pattern: Reverse entire list
prev = None
curr = head

while curr:
    next_temp = curr.next
    curr.next = prev
    prev = curr
    curr = next_temp

# prev is now the new head

# Pattern: Reverse first N nodes
prev = None
curr = head

for _ in range(n):
    next_temp = curr.next
    curr.next = prev
    prev = curr
    curr = next_temp

# prev is new head of reversed portion
```

## Merge Operations
Combine two or more linked lists by adjusting pointers. Common for merging sorted lists or implementing merge sort on linked lists.

**Time: O(n + m) | Space: O(1)**

```python
# Pattern: Merge two sorted lists
dummy = ListNode(0)
tail = dummy

while list1 and list2:
    if list1.val < list2.val:
        tail.next = list1
        list1 = list1.next
    else:
        tail.next = list2
        list2 = list2.next
    tail = tail.next

# Attach remaining nodes
tail.next = list1 if list1 else list2

return dummy.next
```