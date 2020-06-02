# Tree

``` swift
public protocol Tree
```

## Requirements

## Hash

``` swift
associatedtype Hash
```

## size

``` swift
var size: Int
```

## height

``` swift
var height: Int8
```

## has(key:)

``` swift
func has(key: Data) -> Bool
```

## proof(key:)

``` swift
func proof(key: Data) -> (value: Data, proof: Data, exists: Bool)
```

## get(key:)

``` swift
func get(key: Data) -> (index: Int, value: Data, exists: Bool)
```

## get(index:)

``` swift
func get(index: Int) -> (key: Data, value: Data)
```

## set(key:value:)

``` swift
func set(key: Data, value: Data) -> Bool
```

## remove(key:)

``` swift
func remove(key: Data) -> (value: Data, remove: Bool)
```

## hashWithCount()

``` swift
func hashWithCount() -> (hash: Data, count: Int)
```

## hash()

``` swift
func hash() -> Hash
```

## save()

``` swift
func save() -> Hash
```

## load(\_:)

``` swift
func load(_ hash: Hash)
```

## copy()

``` swift
func copy() -> Self
```

## iterate(\_:)

``` swift
func iterate(_ fx: (Data, Data) -> Bool) -> Bool
```

## iterate(start:end:ascending:\_:)

``` swift
func iterate(start: Data, end: Data, ascending: Bool, _ fx: (Data, Data) -> Bool) -> Bool
```
