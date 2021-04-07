# PathToLeaf

PathToLeaf represents an inner path to a leaf node.
Note that the nodes are ordered such that the last one is closest
to the root of the tree.

``` swift
public typealias PathToLeaf<Node: NodeProtocol> = [ProofInnerNode<Node>]
```
