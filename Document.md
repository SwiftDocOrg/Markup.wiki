# Document

``` swift
open class Document: Node 
```

## Inheritance

[`Node`](./Node), `DOM.Document`, `DOM.Document`

## Initializers

### `init?()`

``` swift
public convenience init?() 
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer) 
```

### `init?(builder:)`

``` swift
public convenience init?(@DOMBuilder builder: () -> Node) 
```

### `init?(builder:)`

``` swift
public convenience init?(@DOMBuilder builder: () -> Node) 
```

### `init?(builder:)`

``` swift
public convenience init?(@DOMBuilder builder: () -> Node) 
```

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws 
```

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws 
```

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws 
```

### `init?(version:)`

``` swift
public convenience init?(version: String? = nil) 
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer) 
```

### `init?(builder:)`

``` swift
public convenience init?(@DOMBuilder builder: () -> Node) 
```

### `init?(builder:)`

``` swift
public convenience init?(@DOMBuilder builder: () -> Node) 
```

### `init?(builder:)`

``` swift
public convenience init?(@DOMBuilder builder: () -> Node) 
```

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws 
```

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws 
```

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws 
```

## Properties

### `type`

``` swift
public var type: DocumentType? 
```

### `version`

``` swift
public var version: String? 
```

### `encoding`

``` swift
public var encoding: String.Encoding 
```

### `root`

``` swift
public var root: Element? 
```

### `head`

``` swift
public var head: Element? 
```

### `body`

``` swift
public var body: Element? 
```

### `title`

``` swift
public var title: String? 
```

### `description`

``` swift
public override var description: String 
```

### `properties`

``` swift
public var properties: Properties 
```

### `description`

``` swift
public override var description: String 
```

## Methods

### `insert(child:)`

``` swift
public func insert(child node: Node) 
```

### `clone(behavior:)`

``` swift
public func clone(behavior: CloningBehavior = .recursive) throws -> Self 
```

### `search(xpath:)`

``` swift
public func search(xpath: String) -> [Element] 
```

### `search(xpath:)`

``` swift
public func search(xpath: String) -> [Element] 
```

### `search(xpath:)`

``` swift
public func search(xpath: String) -> [Element] 
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: String) -> XPath.Object? 
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: String) -> XPath.Object? 
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: String) -> XPath.Object? 
```

### `search(xpath:)`

``` swift
public func search(xpath: XPath.Expression) -> [Element] 
```

### `search(xpath:)`

``` swift
public func search(xpath: XPath.Expression) -> [Element] 
```

### `search(xpath:)`

``` swift
public func search(xpath: XPath.Expression) -> [Element] 
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object? 
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object? 
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object? 
```
