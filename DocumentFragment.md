# DocumentFragment

``` swift
public final class DocumentFragment: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init()`

``` swift
public convenience init() 
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer) 
```

### `init(children:)`

``` swift
public convenience init(@DOMBuilder children builder: () -> Node) 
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

### `insert(child:)`

``` swift
public func insert(child node: Node) 
```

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
