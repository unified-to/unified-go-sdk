# CommerceTableMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceTableMapped := shared.CreateCommerceTableMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceTableMapped := shared.CreateCommerceTableMappedStr(string{/* values here */})
```

### 

```go
commerceTableMapped := shared.CreateCommerceTableMappedNumber(float64{/* values here */})
```

### 

```go
commerceTableMapped := shared.CreateCommerceTableMappedBoolean(bool{/* values here */})
```

### 

```go
commerceTableMapped := shared.CreateCommerceTableMappedArrayOfCommerceTable5([]shared.CommerceTable5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceTableMapped.Type {
	case shared.CommerceTableMappedTypeMapOfAny:
		// commerceTableMapped.MapOfAny is populated
	case shared.CommerceTableMappedTypeStr:
		// commerceTableMapped.Str is populated
	case shared.CommerceTableMappedTypeNumber:
		// commerceTableMapped.Number is populated
	case shared.CommerceTableMappedTypeBoolean:
		// commerceTableMapped.Boolean is populated
	case shared.CommerceTableMappedTypeArrayOfCommerceTable5:
		// commerceTableMapped.ArrayOfCommerceTable5 is populated
}
```
