# Expression

``` swift
public final class Expression: RawRepresentable 
```

## Inheritance

`ExpressibleByStringLiteral`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public required init?(rawValue: xmlXPathCompExprPtr) 
```

### `init?(_:)`

``` swift
public convenience init?(_ string: String) 
```

### `init(stringLiteral:)`

``` swift
public convenience init(stringLiteral value: String) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: xmlXPathCompExprPtr
```
