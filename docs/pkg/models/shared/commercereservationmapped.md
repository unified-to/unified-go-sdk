# CommerceReservationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceReservationMapped := shared.CreateCommerceReservationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceReservationMapped := shared.CreateCommerceReservationMappedStr(string{/* values here */})
```

### 

```go
commerceReservationMapped := shared.CreateCommerceReservationMappedNumber(float64{/* values here */})
```

### 

```go
commerceReservationMapped := shared.CreateCommerceReservationMappedBoolean(bool{/* values here */})
```

### 

```go
commerceReservationMapped := shared.CreateCommerceReservationMappedArrayOfCommerceReservation5([]shared.CommerceReservation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceReservationMapped.Type {
	case shared.CommerceReservationMappedTypeMapOfAny:
		// commerceReservationMapped.MapOfAny is populated
	case shared.CommerceReservationMappedTypeStr:
		// commerceReservationMapped.Str is populated
	case shared.CommerceReservationMappedTypeNumber:
		// commerceReservationMapped.Number is populated
	case shared.CommerceReservationMappedTypeBoolean:
		// commerceReservationMapped.Boolean is populated
	case shared.CommerceReservationMappedTypeArrayOfCommerceReservation5:
		// commerceReservationMapped.ArrayOfCommerceReservation5 is populated
}
```
