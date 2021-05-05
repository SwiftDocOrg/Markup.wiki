# Parser.Options

``` swift
public struct Options: OptionSet 
```

## Inheritance

`OptionSet`, `OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int32) 
```

### `init(rawValue:)`

``` swift
public init(rawValue: Int32) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: Int32
```

### `relaxed`

Relaxed parsing

``` swift
public static let relaxed 
```

### `noDefaultDTD`

Do not default a doctype if not found

``` swift
public static let noDefaultDTD 
```

### `suppressErrors`

Suppress errors

``` swift
public static let suppressErrors 
```

### `suppressWarnings`

Suppress warnings

``` swift
public static let suppressWarnings 
```

### `pedantic`

Pedantic error reporting

``` swift
public static let pedantic 
```

### `removeBlankNodes`

Remove blank nodes

``` swift
public static let removeBlankNodes 
```

### `forbidNetworkAccess`

Forbid network access

``` swift
public static let forbidNetworkAccess 
```

### `omitImpliedTags`

Do not add implied html/body... elements

``` swift
public static let omitImpliedTags 
```

### `compact`

Compact small text nodes

``` swift
public static let compact 
```

### `ignoreDocumentEncodingHint`

Ignore internal document encoding hint

``` swift
public static let ignoreDocumentEncodingHint 
```

### `rawValue`

``` swift
public var rawValue: Int32
```

### `relaxed`

Relaxed parser

``` swift
public static let relaxed 
```

### `substituteEntities`

Substitute entities.

``` swift
public static let substituteEntities 
```

### `loadDTDExternalSubset`

Load external subset

``` swift
public static let loadDTDExternalSubset 
```

### `useDefaultDTDAttributes`

Use default DTD attributes

``` swift
public static let useDefaultDTDAttributes 
```

### `validateDTD`

Validate with the DTD

``` swift
public static let validateDTD 
```

### `suppressErrors`

Suppress errors

``` swift
public static let suppressErrors 
```

### `suppressWarnings`

Suppress warnings

``` swift
public static let suppressWarnings 
```

### `pedantic`

Pedantic error reporting

``` swift
public static let pedantic 
```

### `removeBlankNodes`

Remove blank nodes

``` swift
public static let removeBlankNodes 
```

### `useSAX1Interface`

Use the SAX1 interface

``` swift
public static let useSAX1Interface 
```

### `implementXIncludeSubstitution`

Implement XInclude substituion

``` swift
public static let implementXIncludeSubstitution 
```

### `forbidNetworkAccess`

Forbid network access

``` swift
public static let forbidNetworkAccess 
```

### `noContextDictionaryReuse`

Do not reuse the context dictionary

``` swift
public static let noContextDictionaryReuse 
```

### `removeRedundantNamespaceDeclarations`

Remove redundant namespaces declarations

``` swift
public static let removeRedundantNamespaceDeclarations 
```

### `mergeCDATA`

Merge CDATA as text nodes

``` swift
public static let mergeCDATA 
```

### `noXIncludeDelimiterNodes`

Do not generate XINCLUDE START/END nodes

``` swift
public static let noXIncludeDelimiterNodes 
```

### `compact`

Compact small text nodes.

``` swift
public static let compact 
```

> 

### `noXIncludeBaseURIFixup`

Do not fixup XINCLUDE xml:​base uris

``` swift
public static let noXIncludeBaseURIFixup 
```

### `relaxHardcodedLimits`

Relax any hardcoded limit from the parser

``` swift
public static let relaxHardcodedLimits 
```

### `ignoreEncodingHint`

Ignore internal document encoding hint

``` swift
public static let ignoreEncodingHint 
```

### `bigLineNumbers`

Store big lines numbers in text PSVI field

``` swift
public static let bigLineNumbers 
```
