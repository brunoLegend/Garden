# Garden — self-balancing tree implementations

A Java learning project with AVL, red-black, and splay tree implementations.

![Illustrated comparison of AVL, red-black, and splay trees](tree-comparison.svg)

## Implementations

- `avl_nr/` — AVL tree
- `Black_red/` — red-black tree
- `Splay/` — splay tree

Each folder is an independent Java project. Inspect its build files or open it in an IDE to run that implementation.

## When each tree is useful

| Tree | Main advantage | Trade-off |
|---|---|---|
| AVL | Tighter height balance, giving reliable fast lookups | More rotations may be needed after updates |
| Red-black | Balancing rules are less strict, often making updates cheaper while keeping logarithmic operations | Can be less tightly balanced than AVL, so lookups may take more comparisons |
| Splay | Frequently accessed keys move near the root; no stored balance metadata is needed | A single operation can be linear-time, though operation sequences have amortized logarithmic cost |

## Takeaway

There is no universally best tree. AVL is attractive for lookup-heavy workloads, red-black trees balance lookup and update costs, and splay trees can suit workloads with strong locality. These are standard algorithmic properties; benchmark the repository implementations before drawing performance conclusions about this code.