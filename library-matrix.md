# Matrices: solve, inverse, determinant

Linear systems and matrices as lists of rows: Gaussian elimination with partial pivoting; a singular matrix raises.

```warp
use matrix
```

## Examples

```warp
determinant([[1, 2], [3, 4]])
```
→ `-2`

```warp
solve([[2, 1], [1, 3]], [3, 5])
```
→ `[0.8, 1.4]`

```warp
inverse([[4, 7], [2, 6]])
```
→ `[[0.6000000000000001, -0.7000000000000001], [-0.2, 0.4]]`

Source: [lib/matrix.warp](https://github.com/pannous/warp/blob/main/lib/matrix.warp). Back to the [[library reference|library-reference]].
