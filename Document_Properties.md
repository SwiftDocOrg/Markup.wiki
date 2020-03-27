# Document.Properties

``` swift
public struct Properties: OptionSet
```

## Inheritance

`OptionSet`

## Initializers

## init(rawValue:)

``` swift
public init(rawValue: Int32)
```

## init?(rawValue:)

``` swift
public required init?(rawValue: UnsafeMutableRawPointer)
```

## init?(version:)

``` swift
public convenience init?(version: String? = nil)
```

## Properties

## description

``` swift
var description: String
```

## dtdValid

DTD validation was successful

``` swift
let dtdValid = Properties(XML_DOC_DTDVALID)
```

## internalProcessing

Built for internal processing

``` swift
let internalProcessing = Properties(XML_DOC_INTERNAL)
```

## namespaceDefinitions

``` swift
var namespaceDefinitions: [Namespace]
```

## namespaceValid

Document is Namespace valid

``` swift
let namespaceValid = Properties(XML_DOC_NSVALID)
```

## performedXIncludeSubstitution

XInclude substitution was done

``` swift
let performedXIncludeSubstitution = Properties(XML_DOC_XINCLUDE)
```

## properties

``` swift
var properties: Properties
```

## rawValue

``` swift
var rawValue: Int32
```

## userBuilt

Document was built using the API and not by parsing an instance

``` swift
let userBuilt = Properties(XML_DOC_USERBUILT)
```

## wellFormed

Document is XML well formed

``` swift
let wellFormed = Properties(XML_DOC_WELLFORMED)
```

## Methods

## evaluate(xpath:)

``` swift
public func evaluate(xpath: XPath.Expression) -> XPath.Object?
```

## search(xpath:)

``` swift
public func search(xpath: XPath.Expression) -> [Element]
```
