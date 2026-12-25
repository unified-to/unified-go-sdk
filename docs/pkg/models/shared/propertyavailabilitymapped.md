# PropertyAvailabilityMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyAvailabilityMapped := shared.CreatePropertyAvailabilityMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyAvailabilityMapped := shared.CreatePropertyAvailabilityMappedStr(string{/* values here */})
```

### 

```go
propertyAvailabilityMapped := shared.CreatePropertyAvailabilityMappedNumber(float64{/* values here */})
```

### 

```go
propertyAvailabilityMapped := shared.CreatePropertyAvailabilityMappedBoolean(bool{/* values here */})
```

### 

```go
propertyAvailabilityMapped := shared.CreatePropertyAvailabilityMappedArrayOfPropertyAvailability5([]shared.PropertyAvailability5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAvailabilityMapped.Type {
	case shared.PropertyAvailabilityMappedTypeMapOfAny:
		// propertyAvailabilityMapped.MapOfAny is populated
	case shared.PropertyAvailabilityMappedTypeStr:
		// propertyAvailabilityMapped.Str is populated
	case shared.PropertyAvailabilityMappedTypeNumber:
		// propertyAvailabilityMapped.Number is populated
	case shared.PropertyAvailabilityMappedTypeBoolean:
		// propertyAvailabilityMapped.Boolean is populated
	case shared.PropertyAvailabilityMappedTypeArrayOfPropertyAvailability5:
		// propertyAvailabilityMapped.ArrayOfPropertyAvailability5 is populated
}
```
