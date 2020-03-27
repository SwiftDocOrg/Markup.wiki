# Node

``` swift
open class Node: RawRepresentable, Equatable, Hashable, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, `Equatable`, `Hashable`, `RawRepresentable`

## Nested Types

[`Node.SpacePreservingBehavior`](Node_SpacePreservingBehavior)

## Properties

## next

``` swift
var next: Node?
```

## parent

``` swift
var parent: Node?
```

## previous

``` swift
var previous: Node?
```

## Methods

## construct(with:)

``` swift
public static func construct(with rawValue: xmlNodePtr) -> Node?
```

## construct(with:)

``` swift
public static func construct(with rawValue: xmlNodePtr) -> Node?
```
