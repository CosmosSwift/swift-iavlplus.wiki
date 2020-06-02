# PathToLeaf1

PathToLeaf represents an inner path to a leaf node.
Note that the nodes are ordered such that the last one is closest
to the root of the tree.

``` swift
public struct PathToLeaf1<Node: NodeProtocol>: Codable
```

## Inheritance

`Codable`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Node.Hasher.Hash
```

## Initializers

### `init(_:)`

``` swift
public init(_ array: [ProofInnerNode<Node>] = [])
```

## Properties

### `array`

``` swift
var array: [ProofInnerNode<Node>]
```

### `isLeftmost`

``` swift
var isLeftmost: Bool
```

### `isRightmost`

``` swift
var isRightmost: Bool
```

### `count`

``` swift
var count: Int
```

### `last`

``` swift
var last: ProofInnerNode<Node>?
```

### `index`

``` swift
var index: Int64
```

## Methods

### `verify(_:_:)`

`verify` checks that the leaf node's hash + the inner nodes merkle-izes to
the given root. If it returns an error, it means the leafHash or the
PathToLeaf is incorrect.

``` swift
public func verify(_ leafHash: Hash, _ root: Node) -> Bool
```

### `computeRootHash(_:)`

`computeRootHash` computes the root hash assuming some leaf hash.
Does not verify the root hash.

``` swift
public func computeRootHash(_ leafHash: Hash) -> Hash
```

### `dropLast()`

``` swift
public func dropLast() -> PathToLeaf1
```

### `append(_:)`

``` swift
public mutating func append(_ element: ProofInnerNode<Node>)
```

### `dropRoot()`

``` swift
public func dropRoot() throws -> PathToLeaf1
```

### `hasCommonRoot(_:)`

``` swift
public func hasCommonRoot(_ with: Self) -> Bool
```

### `isLeftAdjacent(_:)`

``` swift
public func isLeftAdjacent(_: PathToLeaf1) throws -> Bool
```
