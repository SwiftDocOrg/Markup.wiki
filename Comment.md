# Comment

``` swift
public final class Comment: Node 
```

## Inheritance

[`Node`](./Node), `ExpressibleByStringLiteral`

## Initializers

### `init(content:)`

``` swift
public convenience init(content: String) 
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer) 
```

### `init(stringLiteral:)`

``` swift
public convenience init(stringLiteral value: String) 
```

### `init(_:)`

``` swift
public convenience init(@StringBuilder _ builder: () -> String) 
```

## Methods

### `remove()`

``` swift
public func remove() 
```
