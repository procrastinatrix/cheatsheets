# Trees Reference Sheet

## DFS Traversals (Preorder/Inorder/Postorder)
Visit nodes in different orders using recursion or a stack. Preorder processes root first, inorder processes root between subtrees (gives sorted order for BSTs), postorder processes root last.

**Time: O(n) | Space: O(h) where h is height**

```python
# Pattern: Preorder (root, left, right)
def preorder(node):
    if not node:
        return
    process(node.val)
    preorder(node.left)
    preorder(node.right)

# Pattern: Inorder (left, root, right)
def inorder(node):
    if not node:
        return
    inorder(node.left)
    process(node.val)
    inorder(node.right)

# Pattern: Postorder (left, right, root)
def postorder(node):
    if not node:
        return
    postorder(node.left)
    postorder(node.right)
    process(node.val)
```

## BFS/Level-Order Traversal
Visit nodes level by level using a queue. Useful for finding shortest path, level-based processing, or building level-by-level results.

**Time: O(n) | Space: O(w) where w is max width**

```python
# Pattern: Basic level-order traversal
from collections import deque

def levelOrder(root):
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(level)
    
    return result
```

## BST Operations
Binary Search Trees maintain sorted order where left subtree values are smaller and right subtree values are larger. Search, insert, and delete operations leverage this property.

**Time: O(h) average O(log n), worst O(n) | Space: O(h)**

```python
# Pattern: Search in BST
def search(root, target):
    if not root or root.val == target:
        return root
    
    if target < root.val:
        return search(root.left, target)
    else:
        return search(root.right, target)

# Pattern: Insert in BST
def insert(root, val):
    if not root:
        return TreeNode(val)
    
    if val < root.val:
        root.left = insert(root.left, val)
    else:
        root.right = insert(root.right, val)
    
    return root
```

## Tries (Prefix Trees)
Tree structure where each node represents a character, used for efficient string prefix operations. Common for autocomplete, spell check, and word search problems.

**Time: O(m) where m is word length | Space: O(alphabet_size × m × n)**

```python
# Pattern: Basic Trie implementation
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
    
    def search(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end
    
    def startsWith(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```