# Element

``` swift
public final class Element: Node
```

## Inheritance

[`Node`](Node)

## Initializers

### `init(name:)`

``` swift
public convenience init(name: String)
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
```

## Properties

### `document`

``` swift
var document: Document?
```

### `name`

``` swift
var name: String
```

### `namespace`

``` swift
var namespace: Namespace?
```

### `namespaceDefinitions`

``` swift
var namespaceDefinitions: [Namespace]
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
