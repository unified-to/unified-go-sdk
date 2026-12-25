# PropertyQuoteMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyQuoteMapped := shared.CreatePropertyQuoteMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyQuoteMapped := shared.CreatePropertyQuoteMappedStr(string{/* values here */})
```

### 

```go
propertyQuoteMapped := shared.CreatePropertyQuoteMappedNumber(float64{/* values here */})
```

### 

```go
propertyQuoteMapped := shared.CreatePropertyQuoteMappedBoolean(bool{/* values here */})
```

### 

```go
propertyQuoteMapped := shared.CreatePropertyQuoteMappedArrayOfPropertyQuote5([]shared.PropertyQuote5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyQuoteMapped.Type {
	case shared.PropertyQuoteMappedTypeMapOfAny:
		// propertyQuoteMapped.MapOfAny is populated
	case shared.PropertyQuoteMappedTypeStr:
		// propertyQuoteMapped.Str is populated
	case shared.PropertyQuoteMappedTypeNumber:
		// propertyQuoteMapped.Number is populated
	case shared.PropertyQuoteMappedTypeBoolean:
		// propertyQuoteMapped.Boolean is populated
	case shared.PropertyQuoteMappedTypeArrayOfPropertyQuote5:
		// propertyQuoteMapped.ArrayOfPropertyQuote5 is populated
}
```
