# CommerceLocationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceLocationMapped := shared.CreateCommerceLocationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceLocationMapped := shared.CreateCommerceLocationMappedStr(string{/* values here */})
```

### 

```go
commerceLocationMapped := shared.CreateCommerceLocationMappedNumber(float64{/* values here */})
```

### 

```go
commerceLocationMapped := shared.CreateCommerceLocationMappedBoolean(bool{/* values here */})
```

### 

```go
commerceLocationMapped := shared.CreateCommerceLocationMappedArrayOfCommerceLocation5([]shared.CommerceLocation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceLocationMapped.Type {
	case shared.CommerceLocationMappedTypeMapOfAny:
		// commerceLocationMapped.MapOfAny is populated
	case shared.CommerceLocationMappedTypeStr:
		// commerceLocationMapped.Str is populated
	case shared.CommerceLocationMappedTypeNumber:
		// commerceLocationMapped.Number is populated
	case shared.CommerceLocationMappedTypeBoolean:
		// commerceLocationMapped.Boolean is populated
	case shared.CommerceLocationMappedTypeArrayOfCommerceLocation5:
		// commerceLocationMapped.ArrayOfCommerceLocation5 is populated
}
```
