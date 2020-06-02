# AbsenceOp

``` swift
public struct AbsenceOp<Node: NodeProtocol>: ProofOperatorProtocol, Codable
```

## Inheritance

`Codable`, `ProofOperatorProtocol`

## Nested Type Aliases

### `Hash`

``` swift
typealias Hash = Node.Hasher.Hash
```

### `Key`

``` swift
public typealias Key = Node.Key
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
let type: String
```

## Methods

### `run(_:)`

``` swift
public func run(_ data: [Data]) throws -> [Data]
```
