# CommerceItemvariantMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceItemvariantMapped := shared.CreateCommerceItemvariantMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceItemvariantMapped := shared.CreateCommerceItemvariantMappedStr(string{/* values here */})
```

### 

```go
commerceItemvariantMapped := shared.CreateCommerceItemvariantMappedNumber(float64{/* values here */})
```

### 

```go
commerceItemvariantMapped := shared.CreateCommerceItemvariantMappedBoolean(bool{/* values here */})
```

### 

```go
commerceItemvariantMapped := shared.CreateCommerceItemvariantMappedArrayOfCommerceItemvariant5([]shared.CommerceItemvariant5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceItemvariantMapped.Type {
	case shared.CommerceItemvariantMappedTypeMapOfAny:
		// commerceItemvariantMapped.MapOfAny is populated
	case shared.CommerceItemvariantMappedTypeStr:
		// commerceItemvariantMapped.Str is populated
	case shared.CommerceItemvariantMappedTypeNumber:
		// commerceItemvariantMapped.Number is populated
	case shared.CommerceItemvariantMappedTypeBoolean:
		// commerceItemvariantMapped.Boolean is populated
	case shared.CommerceItemvariantMappedTypeArrayOfCommerceItemvariant5:
		// commerceItemvariantMapped.ArrayOfCommerceItemvariant5 is populated
}
```
