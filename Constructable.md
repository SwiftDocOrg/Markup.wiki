# Constructable

``` swift
public protocol Constructable 
```

## Default Implementations

### `text`

``` swift
public var text: String 
```

### `children`

``` swift
public var children: [Node] 
```

### `firstChildElement(named:)`

``` swift
public func firstChildElement(named name: String) -> Element? 
```

### `parent`

``` swift
public var parent: Element? 
```

### `previous`

``` swift
public var previous: Node? 
```

### `next`

``` swift
public var next: Node? 
```

### `unwrap()`

``` swift
@discardableResult
    public func unwrap() -> Node? 
```

## Requirements

### construct(with:​)

``` swift
static func construct(with rawValue: xmlNodePtr) -> Node?
```
