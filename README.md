# LRU Cache

A C++17 demonstration of a least-recently-used cache. It combines an `std::unordered_map` for key lookup with a custom doubly linked list that tracks most-recently-used to least-recently-used order.

## Behavior

- `get(key)` returns a pointer to the cached node or `nullptr`; a hit moves the node to the front.
- `put(key, value)` inserts or updates an entry and moves it to the front.
- When the positive capacity is exceeded, the least-recently-used entry is evicted.
- A capacity of zero or less makes `put` a no-op.

The cache and linked-list types own raw node pointers. Copy and move operations are disabled to avoid invalid shallow copies. A pointer returned by `get` or `put` refers to internal storage and becomes invalid if its entry is evicted. The implementation is not thread-safe.

## Build and run

```sh
g++ -std=c++17 -Wall -Wextra -Wpedantic main.cpp -o lru-cache
./lru-cache
```

`main.cpp` includes a small demonstration of insertion, lookup, update, and eviction. There is no separate test framework.
