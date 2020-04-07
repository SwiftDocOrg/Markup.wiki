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
var rawValue: Int32
```

### `relaxed`

Relaxed parsing

``` swift
let relaxed
```

### `noDefaultDTD`

Do not default a doctype if not found

``` swift
let noDefaultDTD
```

### `suppressErrors`

Suppress errors

``` swift
let suppressErrors
```

### `suppressWarnings`

Suppress warnings

``` swift
let suppressWarnings
```

### `pedantic`

Pedantic error reporting

``` swift
let pedantic
```

### `removeBlankNodes`

Remove blank nodes

``` swift
let removeBlankNodes
```

### `forbidNetworkAccess`

Forbid network access

``` swift
let forbidNetworkAccess
```

### `omitImpliedTags`

Do not add implied html/body... elements

``` swift
let omitImpliedTags
```

### `compact`

Compact small text nodes

``` swift
let compact
```

### `ignoreDocumentEncodingHint`

Ignore internal document encoding hint

``` swift
let ignoreDocumentEncodingHint
```

### `rawValue`

``` swift
var rawValue: Int32
```

### `relaxed`

Relaxed parser

``` swift
let relaxed
```

### `substituteEntities`

Substitute entities.

``` swift
let substituteEntities
```

### `loadDTDExternalSubset`

Load external subset

``` swift
let loadDTDExternalSubset
```

### `useDefaultDTDAttributes`

Use default DTD attributes

``` swift
let useDefaultDTDAttributes
```

### `validateDTD`

Validate with the DTD

``` swift
let validateDTD
```

### `suppressErrors`

Suppress errors

``` swift
let suppressErrors
```

### `suppressWarnings`

Suppress warnings

``` swift
let suppressWarnings
```

### `pedantic`

Pedantic error reporting

``` swift
let pedantic
```

### `removeBlankNodes`

Remove blank nodes

``` swift
let removeBlankNodes
```

### `useSAX1Interface`

Use the SAX1 interface

``` swift
let useSAX1Interface
```

### `implementXIncludeSubstitution`

Implement XInclude substituion

``` swift
let implementXIncludeSubstitution
```

### `forbidNetworkAccess`

Forbid network access

``` swift
let forbidNetworkAccess
```

### `noContextDictionaryReuse`

Do not reuse the context dictionary

``` swift
let noContextDictionaryReuse
```

### `removeRedundantNamespaceDeclarations`

Remove redundant namespaces declarations

``` swift
let removeRedundantNamespaceDeclarations
```

### `mergeCDATA`

Merge CDATA as text nodes

``` swift
let mergeCDATA
```

### `noXIncludeDelimiterNodes`

Do not generate XINCLUDE START/END nodes

``` swift
let noXIncludeDelimiterNodes
```

### `compact`

Compact small text nodes.

``` swift
let compact
```

> Warning: Modification of the resulting tree isn't allowed

### `noXIncludeBaseURIFixup`

Do not fixup XINCLUDE xml:base uris

``` swift
let noXIncludeBaseURIFixup
```

### `relaxHardcodedLimits`

Relax any hardcoded limit from the parser

``` swift
let relaxHardcodedLimits
```

### `ignoreEncodingHint`

Ignore internal document encoding hint

``` swift
let ignoreEncodingHint
```

### `bigLineNumbers`

Store big lines numbers in text PSVI field

``` swift
let bigLineNumbers
```
