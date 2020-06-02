# SQLiteNodeStorage

This implementation keeps one version in memory and stores committed version to disk in an SQLite database
`self.version` contains the current version which still needs to be committed to the database

``` swift
public final class SQLiteNodeStorage<Key: Comparable & Codable & DataProtocol & InitialisableProtocol, Value: Codable & DataProtocol & InitialisableProtocol, Hasher: HasherProtocol>: NodeStorageProtocol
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
public typealias Node = SQLiteNode<Key, Value, Hasher>
```

## Initializers

### `init(_:)`

Create a new SQLiteNodeStorage from a db file
If the db is not provided, creates an in memory database

``` swift
public init(_ path: String? = nil) throws
```

## Properties

### `roots`

``` swift
var roots
```

### `orphans`

``` swift
var orphans: [Hash]
```

### `version`

``` swift
var version: Int64
```

### `versions`

``` swift
var versions: [Int64]
```

### `newNodes`

Contains all new nodes created in memory not yet saved to the database.
Flushed after calls to `commit()` or `rollback()`

``` swift
var newNodes: [Node]
```

### `dbQueue`

``` swift
var dbQueue: DatabaseQueue
```

### `nodeCache`

Contains all nodes which have been loaded from the database or created in memory

``` swift
var nodeCache: [Hash: Node]
```

### `description`

``` swift
var description: String
```

## Methods

### `root(at:)`

``` swift
public func root(at _: Int64) -> Node?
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

### `commit()`

``` swift
public func commit() throws
```

### `makeEmpty()`

``` swift
public func makeEmpty() -> Node
```

### `makeLeaf(key:value:)`

``` swift
public func makeLeaf(key: Key, value: Value) -> Node
```

### `makeInner(key:left:right:)`

``` swift
public func makeInner(key: Key, left: Node, right: Node) -> Node
```

### `deleteLast()`

``` swift
public func deleteLast() throws
```

### `deleteAll(from:)`

``` swift
public func deleteAll(from _: Int64) throws
```

### `loadOrphans(from:)`

``` swift
private func loadOrphans(from: Int64) throws
```

### `loadRoot(from:)`

``` swift
private func loadRoot(from: Int64) throws
```

### `loadNode(from:lazy:)`

Load the node with given `hash` from the database
if `lazy` is set to true will only load a single node
if `lazy`is set to false, will load the full tree below the node

``` swift
fileprivate func loadNode(from hash: Hash, lazy _: Bool = true) throws -> Node?
```

### `loadNode(from:depth:)`

Load the node with given `hash` from the database and all nodes below to a maximum depth of `depth`
if `depth` == 0, only load the node

``` swift
fileprivate func loadNode(from _: Hash, depth _: UInt8) -> Node?
```

### `save()`

``` swift
private func save() throws
```
