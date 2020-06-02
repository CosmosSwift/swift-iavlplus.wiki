# InMemoryNode

``` swift
public final class InMemoryNode<Key: Comparable & Codable & DataProtocol & InitialisableProtocol, Value: Codable & DataProtocol & InitialisableProtocol, Hasher: HasherProtocol>: NodeProtocol
```

## Inheritance

[`NodeProtocol`](/NodeProtocol)

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Hasher.Hash
```

## Initializers

### `init()`

``` swift
private init()
```

### `init(key:value:version:)`

``` swift
public required init(key: Key, value: Value, version: Int64)
```

### `init(key:left:right:version:)`

``` swift
public required init(key: Key, left: InMemoryNode<Key, Value, Hasher>, right: InMemoryNode<Key, Value, Hasher>, version: Int64)
```

## Properties

### `_key`

``` swift
let _key: Key?
```

### `key`

``` swift
var key: Key
```

### `version`

``` swift
let version: Int64
```

### `nodeType`

``` swift
let nodeType: NodeType
```

### `hash`

``` swift
let hash: Hash
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

### `value`

``` swift
var value: Value?
```

### `inner`

``` swift
var inner: (height: Int8, size: Int64, left: InMemoryNode<Key, Value, Hasher>, right: InMemoryNode<Key, Value, Hasher>)?
```

### `description`

``` swift
var description: String
```

## Methods

### `empty()`

``` swift
public static func empty() -> InMemoryNode<Key, Value, Hasher>
```
