# Document.Properties

``` swift
public struct Properties: OptionSet 
```

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int32) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: Int32
```

### `wellFormed`

Document is XML well formed

``` swift
public static let wellFormed 
```

### `namespaceValid`

Document is Namespace valid

``` swift
public static let namespaceValid 
```

### `dtdValid`

DTD validation was successful

``` swift
public static let dtdValid 
```

### `performedXIncludeSubstitution`

XInclude substitution was done

``` swift
public static let performedXIncludeSubstitution 
```

### `userBuilt`

Document was built using the API and not by parsing an instance

``` swift
public static let userBuilt 
```

### `internalProcessing`

Built for internal processing

``` swift
public static let internalProcessing 
```
