# NodeKey

``` swift
public enum NodeKey<Hasher: HasherProtocol, Coder: CoderProtocol>
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Nested Type Aliases

### `Hash`

``` swift
public typealias Hash = Hasher.Hash
```

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `node`

``` swift
case node(_ hash: Hash)
```

### `orphan`

``` swift
case orphan(_ lastVersion: Int64, _ firstVersion: Int64, _ hash: Hash)
```

### `root`

``` swift
case root(_ version: Int64)
```

## Properties

### `description`

``` swift
var description: String
```

### `prefix`

``` swift
var prefix: String
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `data()`

``` swift
public func data() throws -> Data
```
