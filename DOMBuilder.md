# DOMBuilder

``` swift
@_functionBuilder
public struct DOMBuilder 
```

## Methods

### `buildExpression(_:)`

``` swift
public static func buildExpression(_ node: Node) -> Node 
```

### `buildExpression(_:)`

``` swift
public static func buildExpression(_ string: String) -> Node 
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ children: Node...) -> Node 
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ strings: String...) -> Node 
```

### `buildIf(_:)`

``` swift
public static func buildIf(_ child: Node?) -> Node 
```

### `buildIf(_:)`

``` swift
public static func buildIf(_ string: String?) -> Node 
```

### `buildEither(first:)`

``` swift
public static func buildEither(first: Node) -> Node 
```

### `buildEither(second:)`

``` swift
public static func buildEither(second: Node) -> Node 
```

### `buildEither(first:)`

``` swift
public static func buildEither(first: String) -> Node 
```

### `buildEither(second:)`

``` swift
public static func buildEither(second: String) -> Node 
```
