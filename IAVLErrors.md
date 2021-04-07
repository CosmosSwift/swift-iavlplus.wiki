# IAVLErrors

``` swift
public enum IAVLErrors
```

## Inheritance

`CustomStringConvertible`, `Error`, `LocalizedError`

## Enumeration Cases

### `notImplemented`

``` swift
case notImplemented(function: String)
```

### `invalidNodeKeyPrefix`

``` swift
case invalidNodeKeyPrefix(prefix: String)
```

### `missingKey`

``` swift
case missingKey(key: Data)
```

### `generic`

``` swift
case generic(identifier: String, reason: String)
```

## Properties

### `reason`

``` swift
var reason: String
```

### `description`

``` swift
var description: String
```

### `errorDescription`

``` swift
var errorDescription: String?
```
