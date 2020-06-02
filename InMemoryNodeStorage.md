# InMemoryNodeStorage

``` swift
public final class InMemoryNodeStorage<Key: Comparable & Codable & DataProtocol & InitialisableProtocol, Value: Codable & DataProtocol & InitialisableProtocol, Hasher: HasherProtocol>: NodeStorageProtocol
```

## Inheritance

[`NodeStorageProtocol`](/NodeStorageProtocol)

## Nested Type Aliases

### `Key`

``` swift
public typealias Key = Key
```

### `Value`

``` swift
public typealias Value = Value
```

### `Hasher`

``` swift
public typealias Hasher = Hasher
```

### `Hash`

``` swift
public typealias Hash = Hasher.Hash
```

### `Node`

``` swift
public typealias Node = InMemoryNode<Key, Value, Hasher>
```

## Initializers

### `init()`

``` swift
public init()
```

### `init(_:_:)`

``` swift
public init(_ root: Node, _ version: Int64)
```

## Properties

### `roots`

``` swift
var roots
```

### `orphans`

``` swift
var orphans: [Hash: Int64]
```

### `version`

``` swift
var version: Int64
```

### `versions`

``` swift
var versions: [Int64]
```

### `description`

``` swift
var description: String
```

## Methods

### `root(at:)`

``` swift
public func root(at version: Int64) throws -> InMemoryNode<Key, Value, Hasher>?
```

### `rollback()`

``` swift
public func rollback()
```

### `set(key:value:)`

``` swift
@discardableResult public func set(key: Key, value: Value) throws -> Bool
```

### `remove(key:)`

``` swift
@discardableResult public func remove(key: Key) -> (Value?, Bool)
```

### `deleteLast()`

``` swift
public func deleteLast() throws
```

### `deleteAll(from:)`

``` swift
public func deleteAll(from: Int64) throws
```

### `commit()`

``` swift
public func commit() throws
```

### `makeEmpty()`

``` swift
public func makeEmpty() -> InMemoryNode<Key, Value, Hasher>
```

### `makeLeaf(key:value:)`

``` swift
public func makeLeaf(key: Key, value: Value) -> Node
```

### `makeInner(key:left:right:)`

``` swift
public func makeInner(key: Key, left: Node, right: Node) -> Node
```
