# Collections

Classes over a list: Stack, Queue, Deque, Set, Counter, PriorityQueue and LRUCache, with Java/Python/Rust/C# method spellings as aliases.

```warp
use collections
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
s = Stack()
s.push(1)
s.push(2)
[s.pop(), s.size()]
```
→ `[2, 1]`

```warp
q = Queue([1, 2, 3])
q.enqueue(4)
[q.dequeue(), q.size()]
```
→ `[1, 3]`

```warp
c = Counter(["a", "b", "a", "c", "a"])
[c.get("a"), c.most_common()]
```
→ `[3, 'a']`

```warp
pq = PriorityQueue([5, 1, 3])
[pq.pop(), pq.pop()]
```
→ `[1, 3]`

```warp
Set([1, 2, 3]).intersection(Set([2, 3, 4])).items
```
→ `wasm trap: null reference` (intended: `[2, 3]`)

**Fails today**, a core bug (card set-method): Set's union and intersection trap with a null reference in a program (a class method named remove beside an init breaks them). The bundled collections module also breaks unicode's nfd when both are used (card linked-collections-unicode).

Source: [lib/collections.warp](https://github.com/pannous/warp/blob/main/lib/collections.warp). Back to the [[library reference|library-reference]].
