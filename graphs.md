# Graphs Reference Sheet

## DFS/BFS Traversal
Visit all nodes in a graph using either depth-first (stack/recursion) or breadth-first (queue) approach. DFS good for path finding and cycle detection, BFS good for shortest path in unweighted graphs.

**Time: O(V + E) | Space: O(V)**

```python
# Pattern: DFS (recursive)
def dfs(node, visited):
    if node in visited:
        return
    
    visited.add(node)
    process(node)
    
    for neighbor in graph[node]:
        dfs(neighbor, visited)

# Pattern: BFS (iterative)
from collections import deque

def bfs(start):
    visited = set([start])
    queue = deque([start])
    
    while queue:
        node = queue.popleft()
        process(node)
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

## Shortest Path (Dijkstra, Bellman-Ford)
Find shortest paths from source to all other nodes. Dijkstra uses priority queue for non-negative weights, Bellman-Ford handles negative weights and detects negative cycles.

**Dijkstra Time: O((V + E) log V) | Space: O(V)**
**Bellman-Ford Time: O(V × E) | Space: O(V)**

```python
# Pattern: Dijkstra's algorithm
import heapq

def dijkstra(graph, start):
    distances = {node: float('inf') for node in graph}
    distances[start] = 0
    pq = [(0, start)]  # (distance, node)
    
    while pq:
        curr_dist, node = heapq.heappop(pq)
        
        if curr_dist > distances[node]:
            continue
        
        for neighbor, weight in graph[node]:
            distance = curr_dist + weight
            
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(pq, (distance, neighbor))
    
    return distances

# Pattern: Bellman-Ford algorithm
def bellman_ford(graph, start, n):
    distances = [float('inf')] * n
    distances[start] = 0
    
    # Relax all edges V-1 times
    for _ in range(n - 1):
        for u in range(n):
            for v, weight in graph[u]:
                if distances[u] + weight < distances[v]:
                    distances[v] = distances[u] + weight
    
    # Check for negative cycles
    for u in range(n):
        for v, weight in graph[u]:
            if distances[u] + weight < distances[v]:
                return None  # Negative cycle detected
    
    return distances
```

## Topological Sort
Order nodes in a directed acyclic graph (DAG) so that for every edge u→v, u comes before v. Used for task scheduling, course prerequisites, build systems.

**Time: O(V + E) | Space: O(V)**

```python
# Pattern: Kahn's algorithm (BFS-based)
from collections import deque

def topological_sort(graph, n):
    in_degree = [0] * n
    
    # Calculate in-degrees
    for node in graph:
        for neighbor in graph[node]:
            in_degree[neighbor] += 1
    
    # Start with nodes that have no dependencies
    queue = deque([i for i in range(n) if in_degree[i] == 0])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    # If result doesn't contain all nodes, there's a cycle
    return result if len(result) == n else []

# Pattern: DFS-based topological sort
def topological_sort_dfs(graph, n):
    visited = set()
    result = []
    
    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)
        result.append(node)
    
    for node in range(n):
        if node not in visited:
            dfs(node)
    
    return result[::-1]  # Reverse to get correct order
```

## Union-Find (Disjoint Set)
Track connected components in a graph with efficient union and find operations. Used for dynamic connectivity, cycle detection, and minimum spanning trees.

**Time: O(α(n)) amortized per operation | Space: O(V)**

```python
# Pattern: Union-Find with path compression and union by rank
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]
    
    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)
        
        if root_x == root_y:
            return False  # Already connected
        
        # Union by rank
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1
        
        return True  # Successfully united
    
    def connected(self, x, y):
        return self.find(x) == self.find(y)
```