# Node

``` swift
open class Node: RawRepresentable, Equatable, Hashable, CustomStringConvertible
```

## Inheritance

[`Constructable`](Constructable), `CustomStringConvertible`, `Equatable`, `Hashable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
```

### `init?(_:)`

``` swift
public convenience init?(_ node: Node?)
```

## Properties

### `line`

``` swift
var line: Int
```

### `isBlank`

``` swift
var isBlank: Bool
```

### `spacePreservingBehavior`

``` swift
var spacePreservingBehavior: SpacePreservingBehavior?
```

### `content`

``` swift
var content: String?
```

### `xpath`

``` swift
var xpath: String?
```

### `rawValue`

``` swift
var rawValue: UnsafeMutableRawPointer
```

### `description`

``` swift
var description: String
```

### `parent`

``` swift
var parent: Node?
```

### `previous`

``` swift
var previous: Node?
```

### `next`

``` swift
var next: Node?
```

## Methods

### `construct(with:)`

``` swift
public static func construct(with rawValue: xmlNodePtr) -> Node?
```

### `construct(with:)`

``` swift
public static func construct(with rawValue: xmlNodePtr) -> Node?
```
