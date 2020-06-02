# MutableTree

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

### `init(_:_:)`

``` swift
public init(_ db: inout Storage, _ version: Int64) throws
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
var versions: [Int64: Bool]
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

/        // memDB is initialized but should never be written to
/        memDB := dbm.NewMemDB()
/        return NewMutableTreeWithOpts(db, memDB, cacheSize, nil)
/        if err := validateOptions(opts); err \!= nil {
/            return nil, err
/        }
/
/        ndb := newNodeDB(snapDB, recentDB, cacheSize, opts)
/        head := \&ImmutableTree{ndb: ndb}
/
/        return \&MutableTree{
/            ImmutableTree: head,
/            lastSaved:     head.clone(),
/            orphans:       map\[string\]int64{},
/            versions:      map\[int64\]bool{},
/            ndb:           ndb,
/        }, nil

``` swift
var isEmpty: Bool
```

### `availableVersions`

``` swift
var availableVersions: [Int64]
```

### `hash`

``` swift
var hash: Hash?
```

### `workingHash`

``` swift
var workingHash: Hash
```

### `description`

``` swift
var description: String
```

## Methods

### `versionExists(_:)`

``` swift
public func versionExists(_ version: Int64) -> Bool
```

### `set(key:value:)`

``` swift
@discardableResult public mutating func set(key: Key, value: Value) throws -> Bool
```

### `remove(key:)`

``` swift
@discardableResult public mutating func remove(key: Key) -> (Value?, Bool)
```

### `lazyLoadVersion(_:)`

``` swift
public func lazyLoadVersion(_: Int64) throws -> Int64
```

### `load(version:)`

``` swift
public func load(version _: Int64 = 0) throws -> Int64
```

### `loadVersionForOverwriting(_:)`

``` swift
public mutating func loadVersionForOverwriting(_ targetVersion: Int64) throws -> Int64
```

### `getImmutable(_:)`

``` swift
public func getImmutable(_ version: Int64) throws -> ImmutableTree<Storage>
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

### `delete(_:)`

``` swift
public mutating func delete(_ version: Int64) throws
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
