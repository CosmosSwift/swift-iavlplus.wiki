# RangeProof

``` swift
public struct RangeProof<Node: NodeProtocol>: CustomStringConvertible, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Node.Hasher.Hash
```

### `Hasher`

``` swift
public typealias Hasher = Node.Hasher
```

### `Key`

``` swift
public typealias Key = Node.Key
```

### `Value`

``` swift
public typealias Value = Node.Value
```

## Initializers

### `init(leftPath:innerNodes:leaves:)`

``` swift
public init(leftPath: PathToLeaf<Node>, innerNodes: [PathToLeaf<Node>] = [], leaves: [ProofLeafNode<Node>])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `description`

``` swift
var description: String
```

### `leftPath`

``` swift
var leftPath: PathToLeaf<Node>
```

### `innerNodes`

``` swift
var innerNodes: [PathToLeaf<Node>]
```

### `leaves`

``` swift
var leaves: [ProofLeafNode<Node>]
```

### `hashCalc`

``` swift
let hashCalc
```

### `rootHash`

``` swift
var rootHash: Hash!
```

### `treeEnd`

``` swift
var treeEnd: Bool
```

### `keys`

``` swift
var keys: [Key]
```

### `leftIndex`

``` swift
var leftIndex: Int64
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `verifyItem(_:_:_:)`

``` swift
public func verifyItem(_ rootHash: Hash, _ key: Key, _ value: Value) throws
```

### `verifyAbsence(_:_:)`

``` swift
public func verifyAbsence(_ rootHash: Hash, _ key: Key) throws
```

### `verify(_:)`

``` swift
public func verify(_ rootHash: Hash) -> Bool
```

### `computeRootHash(_:_:_:)`

``` swift
private static func computeRootHash(_ leftPath: PathToLeaf<Node>, _ leaves: [ProofLeafNode<Node>], _ innersq: [PathToLeaf<Node>]) throws -> (rootHash: Hash, treeEnd: Bool)
```
