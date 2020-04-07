# DocumentFragment

``` swift
public final class DocumentFragment: Node
```

## Inheritance

[`Node`](Node)

## Initializers

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
```

### `init?(string:options:)`

``` swift
public convenience init?(string: String, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

### `init?(string:options:)`

``` swift
public convenience init?(string: String, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

## Methods

### `search(xpath:)`

``` swift
public func search(xpath: XPath.Expression) -> [Element]
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object?
```

### `search(xpath:)`

``` swift
public func search(xpath: XPath.Expression) -> [Element]
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object?
```
