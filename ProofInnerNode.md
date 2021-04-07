# ProofInnerNode

``` swift
public struct ProofInnerNode<Node: NodeProtocol>: ProofInnerNodeProtocol, Codable
```

## Inheritance

`Codable`, [`ProofInnerNodeProtocol`](./ProofInnerNodeProtocol)

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Node.Hasher.Hash
```

### `Hasher`

``` swift
public typealias Hasher = Node.Hasher
```

## Initializers

### `init(_:_:_:_:_:)`

``` swift
public init(_ height: Int8, _ size: Int64, _ version: Int64, _ side: Side, _ sideHash: Hash)
```

## Properties

### `height`

``` swift
let height: Int8
```

### `size`

``` swift
let size: Int64
```

### `version`

``` swift
let version: Int64
```

### `side`

``` swift
let side: Side
```

### `sideHash`

``` swift
let sideHash: Hash
```

## Methods

### `hash(_:)`

``` swift
public func hash(_ childHash: Hash) -> Hash
```
