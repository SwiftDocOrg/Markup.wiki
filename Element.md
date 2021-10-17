# Element

``` swift
public final class Element: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(name:attributes:)`

``` swift
public convenience init(name: String, attributes: [String: String] = [:]) 
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer?) 
```

### `init(name:attributes:children:)`

``` swift
public convenience init(name: String, attributes: [String: String] = [:], @DOMBuilder children builder: () -> Node = { DocumentFragment() }) 
```

## Properties

### `document`

``` swift
public var document: Document? 
```

### `name`

``` swift
public var name: String 
```

### `namespace`

``` swift
public var namespace: Namespace? 
```

### `namespaceDefinitions`

``` swift
public var namespaceDefinitions: [Namespace] 
```

## Methods

### `append(sibling:)`

``` swift
public func append(sibling node: Node) 
```

### `prepend(sibling:)`

``` swift
public func prepend(sibling node: Node) 
```

### `replace(with:)`

``` swift
public func replace(with node: Node) 
```

### `insert(child:)`

``` swift
public func insert(child node: Node) 
```

### `wrap(inside:)`

``` swift
public func wrap(inside element: Element) 
```

### `remove()`

``` swift
public func remove() 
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
