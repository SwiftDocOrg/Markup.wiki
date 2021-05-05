# Context

``` swift
public final class Context: RawRepresentable 
```

## Inheritance

`RawRepresentable`

## Initializers

### `init?(document:)`

``` swift
public convenience init?(document: Document) 
```

### `init?(fragment:)`

``` swift
public convenience init?(fragment: DocumentFragment) 
```

### `init?(element:)`

``` swift
public convenience init?(element: Element) 
```

### `init(rawValue:)`

``` swift
public required init(rawValue: xmlXPathContextPtr) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: xmlXPathContextPtr
```

## Methods

### `evaluate(expression:)`

``` swift
public func evaluate(expression: Expression) -> XPath.Object? 
```

### `test(expression:)`

``` swift
public func test(expression: Expression) throws -> Bool 
```
