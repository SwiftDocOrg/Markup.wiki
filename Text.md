# Text

``` swift
public final class Text: Node
```

## Inheritance

[`Node`](Node)

## Initializers

## init(content:)

``` swift
public convenience init(content: String)
```

## init(stringLiteral:)

``` swift
public convenience init(stringLiteral value: String)
```

## init?(rawValue:)

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
```

## Methods

## concatenate(\_:)

``` swift
public func concatenate(_ string: String) throws
```

## merge(with:)

``` swift
public func merge(with node: Text) throws
```

## remove()

``` swift
public func remove()
```
