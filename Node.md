# Node

``` swift
open class Node: RawRepresentable, Equatable, Hashable, CustomStringConvertible 
```

## Inheritance

[`Constructable`](./Constructable), `CustomStringConvertible`, `Equatable`, `Hashable`, `RawRepresentable`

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
public var line: Int 
```

### `isBlank`

``` swift
public var isBlank: Bool 
```

### `spacePreservingBehavior`

``` swift
public var spacePreservingBehavior: SpacePreservingBehavior? 
```

### `content`

``` swift
public var content: String? 
```

### `xpath`

``` swift
public var xpath: String? 
```

### `rawValue`

``` swift
public var rawValue: UnsafeMutableRawPointer
```

### `description`

``` swift
open var description: String 
```

### `parent`

``` swift
public var parent: Node? 
```

### `previous`

``` swift
public var previous: Node? 
```

### `next`

``` swift
public var next: Node? 
```

## Methods

### `construct(with:)`

``` swift
public static func construct(with rawValue: xmlNodePtr?) -> Node? 
```

### `construct(with:)`

``` swift
public static func construct(with rawValue: xmlNodePtr?) -> Node? 
```
