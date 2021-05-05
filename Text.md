# Text

``` swift
public final class Text: Node 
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

### `merge(with:)`

``` swift
public func merge(with node: Text) throws 
```

### `concatenate(_:)`

``` swift
public func concatenate(_ string: String) throws 
```

### `remove()`

``` swift
public func remove() 
```
