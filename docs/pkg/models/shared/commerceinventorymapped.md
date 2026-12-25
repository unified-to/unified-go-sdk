# CommerceInventoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceInventoryMapped := shared.CreateCommerceInventoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceInventoryMapped := shared.CreateCommerceInventoryMappedStr(string{/* values here */})
```

### 

```go
commerceInventoryMapped := shared.CreateCommerceInventoryMappedNumber(float64{/* values here */})
```

### 

```go
commerceInventoryMapped := shared.CreateCommerceInventoryMappedBoolean(bool{/* values here */})
```

### 

```go
commerceInventoryMapped := shared.CreateCommerceInventoryMappedArrayOfCommerceInventory5([]shared.CommerceInventory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceInventoryMapped.Type {
	case shared.CommerceInventoryMappedTypeMapOfAny:
		// commerceInventoryMapped.MapOfAny is populated
	case shared.CommerceInventoryMappedTypeStr:
		// commerceInventoryMapped.Str is populated
	case shared.CommerceInventoryMappedTypeNumber:
		// commerceInventoryMapped.Number is populated
	case shared.CommerceInventoryMappedTypeBoolean:
		// commerceInventoryMapped.Boolean is populated
	case shared.CommerceInventoryMappedTypeArrayOfCommerceInventory5:
		// commerceInventoryMapped.ArrayOfCommerceInventory5 is populated
}
```
