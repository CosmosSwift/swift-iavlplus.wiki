# LazyBox

``` swift
public final class LazyBox<Input, Result>
```

## Initializers

### `init(computation:)`

``` swift
public init(computation: @escaping (Input) -> Result)
```

## Properties

### `_value`

``` swift
var _value: LazyValue<Input, Result>
```

### `queue`

All reads and writes of `_value` must
happen on this queue.

``` swift
let queue
```

## Methods

### `value(input:)`

``` swift
public func value(input: Input) -> Result
```
