# ValueOp

``` swift
public struct ValueOp<Node: NodeProtocol>: ProofOperatorProtocol, Codable
```

## Inheritance

`Codable`, `ProofOperatorProtocol`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Node.Hasher.Hash
```

### `Key`

``` swift
public typealias Key = Node.Key
```

### `Value`

``` swift
public typealias Value = Node.Value
```

## Properties

### `data`

``` swift
var data: Data?
```

### `key`

``` swift
let key: Key
```

### `proof`

``` swift
var proof: RangeProof<Node>
```

### `type`

``` swift
var type: String
```

## Methods

### `run(_:)`

``` swift
public func run(_ data: [Data]) throws -> [Data]
```
