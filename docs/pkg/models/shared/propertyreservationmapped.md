# PropertyReservationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyReservationMapped := shared.CreatePropertyReservationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyReservationMapped := shared.CreatePropertyReservationMappedStr(string{/* values here */})
```

### 

```go
propertyReservationMapped := shared.CreatePropertyReservationMappedNumber(float64{/* values here */})
```

### 

```go
propertyReservationMapped := shared.CreatePropertyReservationMappedBoolean(bool{/* values here */})
```

### 

```go
propertyReservationMapped := shared.CreatePropertyReservationMappedArrayOfPropertyReservation5([]shared.PropertyReservation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyReservationMapped.Type {
	case shared.PropertyReservationMappedTypeMapOfAny:
		// propertyReservationMapped.MapOfAny is populated
	case shared.PropertyReservationMappedTypeStr:
		// propertyReservationMapped.Str is populated
	case shared.PropertyReservationMappedTypeNumber:
		// propertyReservationMapped.Number is populated
	case shared.PropertyReservationMappedTypeBoolean:
		// propertyReservationMapped.Boolean is populated
	case shared.PropertyReservationMappedTypeArrayOfPropertyReservation5:
		// propertyReservationMapped.ArrayOfPropertyReservation5 is populated
}
```
