# HealthcareObservationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareObservationMapped := shared.CreateHealthcareObservationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareObservationMapped := shared.CreateHealthcareObservationMappedStr(string{/* values here */})
```

### 

```go
healthcareObservationMapped := shared.CreateHealthcareObservationMappedNumber(float64{/* values here */})
```

### 

```go
healthcareObservationMapped := shared.CreateHealthcareObservationMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareObservationMapped := shared.CreateHealthcareObservationMappedArrayOfHealthcareObservation5([]shared.HealthcareObservation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareObservationMapped.Type {
	case shared.HealthcareObservationMappedTypeMapOfAny:
		// healthcareObservationMapped.MapOfAny is populated
	case shared.HealthcareObservationMappedTypeStr:
		// healthcareObservationMapped.Str is populated
	case shared.HealthcareObservationMappedTypeNumber:
		// healthcareObservationMapped.Number is populated
	case shared.HealthcareObservationMappedTypeBoolean:
		// healthcareObservationMapped.Boolean is populated
	case shared.HealthcareObservationMappedTypeArrayOfHealthcareObservation5:
		// healthcareObservationMapped.ArrayOfHealthcareObservation5 is populated
}
```
