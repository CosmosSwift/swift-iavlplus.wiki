# MutableTree

The `MutableTree` implementation aims to mimic the equivalent Go `MutableTree`.
However, the design we implement ere is such that we have encapsulated the storage and access
to the nodes into the `NodeStorageProtocol`. Therefore, any loading, saving, deleting, managing of
cache, memory and such is expected to be handled and delegated to the storage implementation itself.
We are providing this struct because as part of the design process, it was implemented before eventually
being carved out in favour of the `NodeStorageProtocol` and the `NodeProtocol`. As it may be
useful as part of the coming development of future CosmosSwift milestones, we keep it as suc for now, albeit
as part of the Legacy module.

``` swift
public struct MutableTree<Storage: NodeStorageProtocol>: CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Storage.Hasher.Hash
```

### `Key`

``` swift
public typealias Key = Storage.Key
```

### `Value`

``` swift
public typealias Value = Storage.Value
```

### `Hasher`

``` swift
public typealias Hasher = Storage.Hasher
```

## Initializers

### `init(_:)`

We implement here a simple initializer taking a storage instance. The specific
strategies around caching, pruning, managing memory and speed of access are
intended to be implemented by the type of storage provided dependin on the specific
use case.

``` swift
public init(_ db: inout Storage) throws
```

## Properties

### `current`

``` swift
var current: (root: Storage.Node, version: Int64)
```

### `lastSaved`

``` swift
var lastSaved: (root: Storage.Node, version: Int64)
```

### `versions`

``` swift
var versions: [Int64]
```

### `version`

``` swift
var version: Int64
```

### `ndb`

``` swift
var ndb: Storage
```

### `isEmpty`

`isEmpty` returns whether or not the tree has any keys.

``` swift
var isEmpty: Bool
```

### `hash`

`hash` returns the hash of the latest saved version of the tree, as returned
by saveVersion. If no versions have been saved, Hash returns nil.

``` swift
var hash: Hash?
```

### `workingHash`

`workingHash` returns the hash of the current working tree.

``` swift
var workingHash: Hash
```

### `description`

``` swift
var description: String
```

## Methods

### `versionExists(_:)`

`versionExists` returns whether or not a version exists.

``` swift
public func versionExists(_ version: Int64) -> Bool
```

### `set(key:value:)`

`set` sets a key in the working tree. Nil values are not supported.

``` swift
@discardableResult public mutating func set(key: Key, value: Value) throws -> Bool
```

### `remove(key:)`

`remove` removes a key from the working tree.

``` swift
@discardableResult public mutating func remove(key: Key) -> (Value?, Bool)
```

### `rollback()`

``` swift
public mutating func rollback()
```

### `getVersioned(_:_:)`

``` swift
public func getVersioned(_ key: Key, _ version: Int64) throws -> (index: Int64, value: Value?)
```

### `saveVersion()`

``` swift
public func saveVersion() throws -> (Hash, Int64)
```

### `deleteLast()`

``` swift
public mutating func deleteLast() throws
```

### `deleteAll(from:)`

``` swift
private mutating func deleteAll(from version: Int64) throws
```

### `getVersionedWithProof(_:_:)`

``` swift
func getVersionedWithProof(_ key: Storage.Key, _ version: Int64) throws -> (Storage.Value?, RangeProof<Storage.Node>)
```

### `getVersionedRangeWithProof(_:_:_:_:)`

``` swift
func getVersionedRangeWithProof(_ start: Storage.Key, _ end: Storage.Key, _ limit: UInt, _ version: Int64) throws -> (
        keys: [Key], values: [Storage.Value], proof: RangeProof<Storage.Node>
    )
```
