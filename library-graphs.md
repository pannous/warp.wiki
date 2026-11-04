# Graphs

Directed or undirected, optionally weighted graphs over int or text nodes, with BFS/DFS, Dijkstra and A*, topological sort, components and minimum spanning trees; iterative, so long chains work.

```warp
use graphs
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
dijkstra_path(graph_of([["home", "a", 4], ["home", "b", 1], ["b", "a", 2], ["a", "work", 1], ["b", "work", 5]], yes), "home", "work")
```
→ `index out of range: 0 not in an empty list at /workspace/cow/trees/wiki-probes/ex/22.warp:2:32`
One-letter texts print in single quotes ('b'), a display quirk: they are texts.

```warp
topological_sort(graph_of([["fetch", "build"], ["build", "test"], ["build", "docs"], ["test", "release"]], yes))
```
→ `["fetch", "build", "test", "docs", "release"]`

**Fails today as a standalone program** (core, card linked-collections-unicode): the bundled copy of the module gives `index out of range: 0 not in an empty list`; this result is the module compiled from source (as `warp test` does).

```warp
connected_components(graph_of([[1, 2], [2, 3], [4, 5]], no))
```
→ `[[1, 2, 3], [4, 5]]`

**Fails today as a standalone program** (core, card linked-collections-unicode): the bundled copy of the module gives `index out of range: 0 not in an empty list`; this result is the module compiled from source (as `warp test` does).

```warp
bfs(graph_of([["a", "b"], ["a", "c"], ["b", "d"]], no), "a")
```
→ `['a', 'b', 'c', 'd']`

**Fails today as a standalone program** (core, card linked-collections-unicode): the bundled copy of the module gives `index out of range: 0 not in an empty list`; this result is the module compiled from source (as `warp test` does).

Source: [lib/graphs.warp](https://github.com/pannous/warp/blob/main/lib/graphs.warp). Back to the [[library reference|library-reference]].
