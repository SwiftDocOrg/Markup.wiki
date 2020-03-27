# Context

``` swift
public final class Context: RawRepresentable
```

## Inheritance

`RawRepresentable`

## Initializers

## init(rawValue:)

``` swift
public required init(rawValue: xmlXPathContextPtr)
```

## init?(document:)

``` swift
public convenience init?(document: Document)
```

## init?(element:)

``` swift
public convenience init?(element: Element)
```

## init?(fragment:)

``` swift
public convenience init?(fragment: DocumentFragment)
```

## Properties

## rawValue

``` swift
var rawValue: xmlXPathContextPtr
```

## Methods

## evaluate(expression:)

``` swift
public func evaluate(expression: Expression) -> XPath.Object?
```

## test(expression:)

``` swift
public func test(expression: Expression) throws -> Bool
```
