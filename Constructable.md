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

### `firstChildElement`

``` swift
public var firstChildElement: Element? 
```

### `firstChildElement(named:)`

``` swift
public func firstChildElement(named name: String) -> Element? 
```

### `lastChildElement`

``` swift
public var lastChildElement: Element? 
```

### `lastChildElement(named:)`

``` swift
public func lastChildElement(named name: String) -> Element? 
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

### `firstChild`

``` swift
public var firstChild: Node? 
```

### `lastChild`

``` swift
public var lastChild: Node? 
```

### `unwrap()`

``` swift
@discardableResult
    public func unwrap() -> Node? 
```

## Requirements

### construct(with:​)

``` swift
static func construct(with rawValue: xmlNodePtr?) -> Node?
```
