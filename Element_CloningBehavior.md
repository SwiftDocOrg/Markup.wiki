# Element.CloningBehavior

``` swift
public enum CloningBehavior
```

## Inheritance

`Int32`

## Enumeration Cases

## default

``` swift
case default
```

## recursive

do a recursive copy (properties, namespaces and children when applicable)

``` swift
case recursive
```

## shallow

copy properties and namespaces (when applicable)

``` swift
case shallow
```

## Initializers

## init(name:)

``` swift
public convenience init(name: String)
```

## init?(rawValue:)

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
```

## Properties

## document

``` swift
var document: Document?
```

## name

``` swift
var name: String
```

## Methods

## append(sibling:)

``` swift
public func append(sibling node: Node)
```

## insert(child:)

``` swift
public func insert(child node: Node)
```

## prepend(sibling:)

``` swift
public func prepend(sibling node: Node)
```

## remove()

``` swift
public func remove()
```

## replace(with:)

``` swift
public func replace(with node: Node)
```

## wrap(inside:)

``` swift
public func wrap(inside element: Element)
```
