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
→ `index out of range: 0 not in an empty list at /workspace/cow/trees/wiki-probes/ex/23.warp:2:35`

```warp
connected_components(graph_of([[1, 2], [2, 3], [4, 5]], no))
```
→ `index out of range: 0 not in an empty list at /workspace/cow/trees/wiki-probes/ex/24.warp:2:39`

```warp
bfs(graph_of([["a", "b"], ["a", "c"], ["b", "d"]], no), "a")
```
→ `index out of range: 0 not in an empty list at /workspace/cow/trees/wiki-probes/ex/25.warp:2:22`

Source: [lib/graphs.warp](https://github.com/pannous/warp/blob/main/lib/graphs.warp). Back to the [[library reference|library-reference]].
