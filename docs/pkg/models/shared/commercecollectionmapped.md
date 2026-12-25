# CommerceCollectionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceCollectionMapped := shared.CreateCommerceCollectionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceCollectionMapped := shared.CreateCommerceCollectionMappedStr(string{/* values here */})
```

### 

```go
commerceCollectionMapped := shared.CreateCommerceCollectionMappedNumber(float64{/* values here */})
```

### 

```go
commerceCollectionMapped := shared.CreateCommerceCollectionMappedBoolean(bool{/* values here */})
```

### 

```go
commerceCollectionMapped := shared.CreateCommerceCollectionMappedArrayOfCommerceCollection5([]shared.CommerceCollection5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceCollectionMapped.Type {
	case shared.CommerceCollectionMappedTypeMapOfAny:
		// commerceCollectionMapped.MapOfAny is populated
	case shared.CommerceCollectionMappedTypeStr:
		// commerceCollectionMapped.Str is populated
	case shared.CommerceCollectionMappedTypeNumber:
		// commerceCollectionMapped.Number is populated
	case shared.CommerceCollectionMappedTypeBoolean:
		// commerceCollectionMapped.Boolean is populated
	case shared.CommerceCollectionMappedTypeArrayOfCommerceCollection5:
		// commerceCollectionMapped.ArrayOfCommerceCollection5 is populated
}
```
