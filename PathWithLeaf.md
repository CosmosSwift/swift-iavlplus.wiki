# PathWithLeaf

``` swift
public struct PathWithLeaf<Node: NodeProtocol>: CustomStringConvertible, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Node.Hasher.Hash
```

## Properties

### `path`

``` swift
let path: PathToLeaf<Node>
```

### `proofLeaf`

``` swift
let proofLeaf: ProofLeafNode<Node>
```

### `description`

``` swift
var description: String
```

## Methods

### `verify(_:)`

`verify` checks that the leaf node's hash + the inner nodes merkle-izes to
the given root. If it returns an error, it means the leafHash or the
PathToLeaf is incorrect.

``` swift
public func verify(_ root: Node) throws -> Bool
```

### `computeRootHash()`

``` swift
public func computeRootHash() -> Hash
```
