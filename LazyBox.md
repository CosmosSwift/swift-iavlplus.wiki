# LazyBox

``` swift
public final class LazyBox<Input, Result>
```

## Initializers

### `init(computation:)`

``` swift
public init(computation: @escaping (Input) -> Result)
```

## Methods

### `value(input:)`

``` swift
public func value(input: Input) -> Result
```
