# LRU Cache (C++)

## Problem Statement
Implement an LRU (Least Recently Used) Cache that supports:
- get(key): returns value if key exists, else -1
- put(key, value): inserts or updates a key
Both operations must run in O(1) time.

When capacity is exceeded, remove the least recently used item.

## Data Structures Used
- unordered_map<int, Node*> for O(1) access
- Doubly Linked List to maintain usage order

## Approach
- Most recently used item is placed near the head
- Least recently used item is near the tail
- On get(): move node to front
- On put(): insert/update and evict LRU if needed

## Time & Space Complexity
- get(): O(1)
- put(): O(1)
- Space: O(capacity)

## Sample Input / Output
```cpp
cache.put(1, 10);
cache.put(2, 20);
cache.get(1); // returns 10
cache.put(3, 30); // evicts key 2
cache.get(2); // returns -1
