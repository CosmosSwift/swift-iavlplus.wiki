# HasherProtocol

``` swift
public protocol HasherProtocol
```

## Requirements

## Hash

``` swift
associatedtype Hash
```

## Coder

``` swift
associatedtype Coder
```

## hash(\_:)

``` swift
static func hash<Data: DataProtocol>(_ value: Data) -> Hash
```

## hashLeaf(key:valueHash:version:)

``` swift
static func hashLeaf<Key: DataProtocol>(key: Key, valueHash: Hash, version: Int64) -> Hash
```

## hashInner(height:size:leftHash:rightHash:version:)

``` swift
static func hashInner(height: Int8, size: Int64, leftHash: Hash, rightHash: Hash, version: Int64) -> Hash
```
