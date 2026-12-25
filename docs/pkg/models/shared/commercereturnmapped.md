# CommerceReturnMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceReturnMapped := shared.CreateCommerceReturnMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceReturnMapped := shared.CreateCommerceReturnMappedStr(string{/* values here */})
```

### 

```go
commerceReturnMapped := shared.CreateCommerceReturnMappedNumber(float64{/* values here */})
```

### 

```go
commerceReturnMapped := shared.CreateCommerceReturnMappedBoolean(bool{/* values here */})
```

### 

```go
commerceReturnMapped := shared.CreateCommerceReturnMappedArrayOfCommerceReturn5([]shared.CommerceReturn5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceReturnMapped.Type {
	case shared.CommerceReturnMappedTypeMapOfAny:
		// commerceReturnMapped.MapOfAny is populated
	case shared.CommerceReturnMappedTypeStr:
		// commerceReturnMapped.Str is populated
	case shared.CommerceReturnMappedTypeNumber:
		// commerceReturnMapped.Number is populated
	case shared.CommerceReturnMappedTypeBoolean:
		// commerceReturnMapped.Boolean is populated
	case shared.CommerceReturnMappedTypeArrayOfCommerceReturn5:
		// commerceReturnMapped.ArrayOfCommerceReturn5 is populated
}
```
