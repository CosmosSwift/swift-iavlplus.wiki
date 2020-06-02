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

## Properties

### `key`

``` swift
let key: Node.Key
```

### `valueHash`

``` swift
let valueHash: Hash
```

### `version`

``` swift
let version: Int64
```

## Methods

### `hash()`

``` swift
public func hash() -> Hash
```
