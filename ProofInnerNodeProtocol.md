# ProofInnerNodeProtocol

``` swift
public protocol ProofInnerNodeProtocol
```

## Requirements

## Node

``` swift
associatedtype Node
```

## Hash

``` swift
typealias Hash = Node.Hasher.Hash
```

## size

``` swift
var size: Int64
```

## side

``` swift
var side: Side
```

## sideHash

``` swift
var sideHash: Hash
```

## hash(\_:)

``` swift
func hash(_ childHash: Hash) -> Hash
```
