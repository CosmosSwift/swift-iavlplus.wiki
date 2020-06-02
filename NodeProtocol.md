# NodeProtocol

``` swift
public protocol NodeProtocol: CustomStringConvertible, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Requirements

## Key

``` swift
associatedtype Key
```

## Value

``` swift
associatedtype Value
```

## Hasher

``` swift
associatedtype Hasher
```

## key

``` swift
var key: Key
```

## version

``` swift
var version: Int64
```

## value

``` swift
var value: Value?
```

## inner

``` swift
var inner: (height: Int8, size: Int64, left: Self, right: Self)?
```

## hash

``` swift
var hash: Hasher.Hash
```

## isEmpty

``` swift
var isEmpty: Bool
```
