# CoderProtocol

The protocol Coder describes the primitives required to serialize structures.
A Coder accumulates bytes into a buffer which can then be pushed to storage.
The reference implementation uses Amino.

``` swift
public protocol CoderProtocol
```

## Requirements

### encode(\_:​int64:​)

``` swift
static func encode(_ to: inout Data, int64: Int64)
```

### encode(\_:​int8:​)

``` swift
static func encode(_ to: inout Data, int8: Int8)
```

### encode(\_:​bytes:​)

``` swift
static func encode<Bytes: DataProtocol>(_ to: inout Data, bytes: Bytes)
```

### decode(\_:​from:​)

``` swift
static func decode<T: Decodable>(_ type: T.Type, from: Data) throws -> T
```

### encode(\_:​)

``` swift
static func encode<T: Encodable>(_ object: T) throws -> Data
```
