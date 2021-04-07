# ProofLeafNode

``` swift
public struct ProofLeafNode<Node: NodeProtocol>: Codable
```

## Inheritance

`Codable`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Node.Hasher.Hash
```

### `Hasher`

``` swift
public typealias Hasher = Node.Hasher
```

## Methods

### `hash()`

``` swift
public func hash() -> Hash
```
