
### Definition

- `Binary trees` is a special case of trees where each node can have at most 2 children. Also, these children are named: `left child` or `right child`.
- A very useful specialization of binary trees is `binary search tree` (BST) where nodes are conventionally ordered in a certain manner.
- By convention, the `left children < parent < right children`, and this rule propagates recursively across the tree.

### Terminology

- `Root`: is the top node in the tree.
- `Child`: any node that is emerged from an upper node.
- `Parent`/Internal Node: node with at least one child.
- `Siblings`: nodes sharing the same parent.
- `Leaf`: node with no children.
- `Edge`: the link between two nodes (i.e a parent and its child).
- `Path`: the sequence of links and nodes to reach from one node to a descedant.
- `Height` of node: the number of links between a node and the furthest leaf.
- `Depth` of node: the number of links between a node and the root.

[![tree.png](https://github.com/qingqingqingli/ft_containers/wiki/images/tree.png)](https://github.com/qingqingqingli/ft_containers/wiki/binary_search_tree)

### Motivation

- The logarithmic time for search, insertion and deletion is all `O(log(n))`.

### Recursion
- Think of each node in a tree as a separate standalone tree.

### Difference between BT and BST
- `Binary tree` is a tree whose element have at most 2 children
- `Binary search tree` is a node-based tree which has the following characteristics:
	- Left child of a node contains node with keys lesser than the node's key
	- Right child of a node contains node with keys greater than the node's key
	- The left and right subtree each must also be a binary search tree.
	- There must be no duplicate nodes.

### Resources
- [Difference between Binary Tree and Binary Search Tree](https://www.geeksforgeeks.org/difference-between-binary-tree-and-binary-search-tree/)