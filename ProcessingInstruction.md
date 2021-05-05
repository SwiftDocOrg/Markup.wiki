# ProcessingInstruction

``` swift
public final class ProcessingInstruction: Node 
```

## Inheritance

[`Node`](./Node)

## Initializers

### `init(target:content:)`

``` swift
public convenience init(target: String, content: String?) 
```

### `init?(rawValue:)`

``` swift
public required init?(rawValue: UnsafeMutableRawPointer) 
```

### `init(target:_:)`

``` swift
public convenience init(target: String, @StringBuilder _ builder: () -> String) 
```

## Properties

### `target`

``` swift
public var target: String 
```

## Methods

### `remove()`

``` swift
public func remove() 
```
