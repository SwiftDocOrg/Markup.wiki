# Parser.Options

``` swift
public struct Options: OptionSet
```

## Inheritance

`OptionSet`, `OptionSet`

## Initializers

## init(rawValue:)

``` swift
public init(rawValue: Int32)
```

## init(rawValue:)

``` swift
public init(rawValue: Int32)
```

## init?(string:baseURL:encoding:options:)

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

## init?(string:baseURL:encoding:options:)

``` swift
public convenience init?(string: String, baseURL url: URL? = nil, encoding: String.Encoding = .utf8, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

## init?(string:options:)

``` swift
public convenience init?(string: String, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

## init?(string:options:)

``` swift
public convenience init?(string: String, options: Parser.Options = [.suppressWarnings, .suppressErrors, .relaxed]) throws
```

## Properties

## bigLineNumbers

Store big lines numbers in text PSVI field

``` swift
let bigLineNumbers = Options(XML_PARSE_BIG_LINES)
```

## compact

Compact small text nodes

``` swift
let compact = Options(HTML_PARSE_COMPACT)
```

## compact

Compact small text nodes.

``` swift
let compact = Options(XML_PARSE_COMPACT)
```

> Warning: Modification of the resulting tree isn't allowed

## forbidNetworkAccess

Forbid network access

``` swift
let forbidNetworkAccess = Options(XML_PARSE_NONET)
```

## forbidNetworkAccess

Forbid network access

``` swift
let forbidNetworkAccess = Options(HTML_PARSE_NONET)
```

## ignoreDocumentEncodingHint

Ignore internal document encoding hint

``` swift
let ignoreDocumentEncodingHint = Options(HTML_PARSE_IGNORE_ENC)
```

## ignoreEncodingHint

Ignore internal document encoding hint

``` swift
let ignoreEncodingHint = Options(XML_PARSE_IGNORE_ENC)
```

## implementXIncludeSubstitution

Implement XInclude substituion

``` swift
let implementXIncludeSubstitution = Options(XML_PARSE_XINCLUDE)
```

## loadDTDExternalSubset

Load external subset

``` swift
let loadDTDExternalSubset = Options(XML_PARSE_DTDLOAD)
```

## mergeCDATA

Merge CDATA as text nodes

``` swift
let mergeCDATA = Options(XML_PARSE_NOCDATA)
```

## noContextDictionaryReuse

Do not reuse the context dictionary

``` swift
let noContextDictionaryReuse = Options(XML_PARSE_NODICT)
```

## noDefaultDTD

Do not default a doctype if not found

``` swift
let noDefaultDTD = Options(HTML_PARSE_NODEFDTD)
```

## noXIncludeBaseURIFixup

Do not fixup XINCLUDE xml:base uris

``` swift
let noXIncludeBaseURIFixup = Options(XML_PARSE_NOBASEFIX)
```

## noXIncludeDelimiterNodes

Do not generate XINCLUDE START/END nodes

``` swift
let noXIncludeDelimiterNodes = Options(XML_PARSE_NOXINCNODE)
```

## omitImpliedTags

Do not add implied html/body... elements

``` swift
let omitImpliedTags = Options(HTML_PARSE_NOIMPLIED)
```

## pedantic

Pedantic error reporting

``` swift
let pedantic = Options(XML_PARSE_PEDANTIC)
```

## pedantic

Pedantic error reporting

``` swift
let pedantic = Options(HTML_PARSE_PEDANTIC)
```

## rawValue

``` swift
var rawValue: Int32
```

## rawValue

``` swift
var rawValue: Int32
```

## relaxHardcodedLimits

Relax any hardcoded limit from the parser

``` swift
let relaxHardcodedLimits = Options(XML_PARSE_HUGE)
```

## relaxed

Relaxed parsing

``` swift
let relaxed = Options(HTML_PARSE_RECOVER)
```

## relaxed

Relaxed parser

``` swift
let relaxed = Options(XML_PARSE_RECOVER)
```

## removeBlankNodes

Remove blank nodes

``` swift
let removeBlankNodes = Options(HTML_PARSE_NOBLANKS)
```

## removeBlankNodes

Remove blank nodes

``` swift
let removeBlankNodes = Options(XML_PARSE_NOBLANKS)
```

## removeRedundantNamespaceDeclarations

Remove redundant namespaces declarations

``` swift
let removeRedundantNamespaceDeclarations = Options(XML_PARSE_NSCLEAN)
```

## substituteEntities

Substitute entities.

``` swift
let substituteEntities = Options(XML_PARSE_NOENT)
```

## suppressErrors

Suppress errors

``` swift
let suppressErrors = Options(HTML_PARSE_NOERROR)
```

## suppressErrors

Suppress errors

``` swift
let suppressErrors = Options(XML_PARSE_NOERROR)
```

## suppressWarnings

Suppress warnings

``` swift
let suppressWarnings = Options(XML_PARSE_NOWARNING)
```

## suppressWarnings

Suppress warnings

``` swift
let suppressWarnings = Options(HTML_PARSE_NOWARNING)
```

## useDefaultDTDAttributes

Use default DTD attributes

``` swift
let useDefaultDTDAttributes = Options(XML_PARSE_DTDATTR)
```

## useSAX1Interface

Use the SAX1 interface

``` swift
let useSAX1Interface = Options(XML_PARSE_SAX1)
```

## validateDTD

Validate with the DTD

``` swift
let validateDTD = Options(XML_PARSE_DTDVALID)
```
