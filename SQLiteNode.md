# SQLiteNode

``` swift
public final class SQLiteNode<Key: Comparable & Codable & DataProtocol & InitialisableProtocol, Value: Codable & DataProtocol & InitialisableProtocol, Hasher: HasherProtocol>: NodeProtocol
```

## Inheritance

[`NodeProtocol`](/NodeProtocol)

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Hasher.Hash
```

## Initializers

### `init(version:)`

``` swift
private init(version: Int64)
```

### `init(hash:key:value:version:storage:)`

``` swift
fileprivate init(hash: Hash, key: Key, value: Value, version: Int64, storage: SQLiteNodeStorage<Key, Value, Hasher>)
```

### `init(hash:key:height:size:leftHash:rightHash:version:storage:)`

``` swift
fileprivate init(hash: Hash, key: Key, height: Int8, size: Int64, leftHash: Hash, rightHash: Hash, version: Int64, storage: SQLiteNodeStorage<Key, Value, Hasher>)
```

### `init(key:value:version:)`

``` swift
fileprivate init(key: Key, value: Value, version: Int64)
```

### `init(key:left:right:version:)`

``` swift
fileprivate init(key: Key, left: SQLiteNode<Key, Value, Hasher>, right: SQLiteNode<Key, Value, Hasher>, version: Int64)
```

### `init(key:height:size:leftHash:rightHash:version:)`

``` swift
fileprivate init(key: Key, height: Int8, size: Int64, leftHash: Hash, rightHash: Hash, version: Int64)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `storage`

``` swift
var storage: SQLiteNodeStorage<Key, Value, Hasher>?
```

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
var inner: (height: Int8, size: Int64, left: SQLiteNode<Key, Value, Hasher>, right: SQLiteNode<Key, Value, Hasher>)?
```

### `description`

``` swift
var description: String
```

## Methods

### `empty(_:)`

``` swift
public static func empty(_ version: Int64 = 0) -> SQLiteNode<Key, Value, Hasher>
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
