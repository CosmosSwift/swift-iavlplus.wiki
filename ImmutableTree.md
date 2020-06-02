# ImmutableTree

``` swift
public struct ImmutableTree<Storage: NodeStorageProtocol>: CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Storage.Hasher.Hash
```

### `Node`

``` swift
public typealias Node = Storage.Node
```

### `Key`

``` swift
public typealias Key = Storage.Key
```

### `Value`

``` swift
public typealias Value = Storage.Value
```

## Initializers

### `init(_:_:)`

``` swift
public init(_ storage: Storage, _ version: Int64) throws
```

### `init(_:)`

``` swift
public init(_ it: ImmutableTree)
```

## Properties

### `ndb`

``` swift
let ndb: Storage
```

### `root`

``` swift
var root: Node
```

### `version`

``` swift
var version: Int64
```

### `size`

``` swift
var size: Int64
```

### `height`

``` swift
var height: Int8
```

### `hash`

``` swift
var hash: Hash
```

### `description`

``` swift
var description: String
```

## Methods

### `next(key:)`

``` swift
public func next(key: Key) -> Key?
```

### `has(_:)`

``` swift
public func has(_ key: Key) -> Bool
```

### `clone(_:)`

``` swift
public func clone(_ version: Int64) throws -> ImmutableTree<Storage>
```

### `get(_:)`

``` swift
public func get(_ key: Key) -> (index: Int64, value: Value?)
```

### `getByIndex(_:)`

``` swift
public func getByIndex(_ index: Int64) -> (key: Key, value: Value)?
```

### `iterate(_:)`

``` swift
public func iterate(_ calling: (Key, Value) -> Bool) -> Bool
```

### `iterateRange(_:_:_:_:)`

``` swift
public func iterateRange(_ start: Key, _ end: Key, _ ascending: Bool, _ calling: (Key, Value, Int64) -> Bool) -> Bool
```

### `nodeSize()`

``` swift
public func nodeSize() -> Int
```

### `getRangeWithProof(_:_:_:)`

``` swift
public func getRangeWithProof(_ start: Storage.Key?, _ end: Storage.Key?, _ limit: UInt) throws -> (keys: [Storage.Key], value: [Storage.Value], proof: RangeProof<Storage.Node>)
```

### `getWithProof(_:)`

``` swift
public func getWithProof(_ key: Storage.Key) throws -> (value: Storage.Value?, proof: RangeProof<Storage.Node>)
```
