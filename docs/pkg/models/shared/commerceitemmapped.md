# CommerceItemMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceItemMapped := shared.CreateCommerceItemMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceItemMapped := shared.CreateCommerceItemMappedStr(string{/* values here */})
```

### 

```go
commerceItemMapped := shared.CreateCommerceItemMappedNumber(float64{/* values here */})
```

### 

```go
commerceItemMapped := shared.CreateCommerceItemMappedBoolean(bool{/* values here */})
```

### 

```go
commerceItemMapped := shared.CreateCommerceItemMappedArrayOfCommerceItem5([]shared.CommerceItem5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceItemMapped.Type {
	case shared.CommerceItemMappedTypeMapOfAny:
		// commerceItemMapped.MapOfAny is populated
	case shared.CommerceItemMappedTypeStr:
		// commerceItemMapped.Str is populated
	case shared.CommerceItemMappedTypeNumber:
		// commerceItemMapped.Number is populated
	case shared.CommerceItemMappedTypeBoolean:
		// commerceItemMapped.Boolean is populated
	case shared.CommerceItemMappedTypeArrayOfCommerceItem5:
		// commerceItemMapped.ArrayOfCommerceItem5 is populated
}
```
