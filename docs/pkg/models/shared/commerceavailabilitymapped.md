# CommerceAvailabilityMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceAvailabilityMapped := shared.CreateCommerceAvailabilityMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceAvailabilityMapped := shared.CreateCommerceAvailabilityMappedStr(string{/* values here */})
```

### 

```go
commerceAvailabilityMapped := shared.CreateCommerceAvailabilityMappedNumber(float64{/* values here */})
```

### 

```go
commerceAvailabilityMapped := shared.CreateCommerceAvailabilityMappedBoolean(bool{/* values here */})
```

### 

```go
commerceAvailabilityMapped := shared.CreateCommerceAvailabilityMappedArrayOfCommerceAvailability5([]shared.CommerceAvailability5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceAvailabilityMapped.Type {
	case shared.CommerceAvailabilityMappedTypeMapOfAny:
		// commerceAvailabilityMapped.MapOfAny is populated
	case shared.CommerceAvailabilityMappedTypeStr:
		// commerceAvailabilityMapped.Str is populated
	case shared.CommerceAvailabilityMappedTypeNumber:
		// commerceAvailabilityMapped.Number is populated
	case shared.CommerceAvailabilityMappedTypeBoolean:
		// commerceAvailabilityMapped.Boolean is populated
	case shared.CommerceAvailabilityMappedTypeArrayOfCommerceAvailability5:
		// commerceAvailabilityMapped.ArrayOfCommerceAvailability5 is populated
}
```
