# Element.CloningBehavior

``` swift
public enum CloningBehavior: Int32 
```

## Inheritance

`Int32`

## Enumeration Cases

### `` `default` ``

``` swift
case `default` = 0
```

### `recursive`

do a recursive copy (properties, namespaces and children when applicable)

``` swift
case recursive = 1
```

### `shallow`

copy properties and namespaces (when applicable)

``` swift
case shallow = 2
```
