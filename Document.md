# Document

``` swift
public final class Document: DOM.Document
```

## Inheritance

[`Node`](Node), `DOM.Document`, `DOM.Document`

## Initializers

### `init?()`

``` swift
public convenience init?()
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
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

### `init?(string:baseURL:encoding:options:)`

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

## Properties

### `type`

``` swift
var type: DocumentType?
```

### `version`

``` swift
var version: String?
```

### `encoding`

``` swift
var encoding: String.Encoding
```

### `root`

``` swift
var root: Element?
```

### `head`

``` swift
var head: Element?
```

### `body`

``` swift
var body: Element?
```

### `title`

``` swift
var title: String?
```

### `description`

``` swift
var description: String
```

### `properties`

``` swift
var properties: Properties
```

### `namespaceDefinitions`

``` swift
var namespaceDefinitions: [Namespace]
```

### `description`

``` swift
var description: String
```

## Methods

### `search(xpath:)`

``` swift
public func search(xpath: String) -> [Element]
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: String) -> XPath.Object?
```

### `search(xpath:)`

``` swift
public func search(xpath: XPath.Expression) -> [Element]
```

### `evaluate(xpath:)`

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object?
```
