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
var rawValue: Int32
```

### `wellFormed`

Document is XML well formed

``` swift
let wellFormed
```

### `namespaceValid`

Document is Namespace valid

``` swift
let namespaceValid
```

### `dtdValid`

DTD validation was successful

``` swift
let dtdValid
```

### `performedXIncludeSubstitution`

XInclude substitution was done

``` swift
let performedXIncludeSubstitution
```

### `userBuilt`

Document was built using the API and not by parsing an instance

``` swift
let userBuilt
```

### `internalProcessing`

Built for internal processing

``` swift
let internalProcessing
```
