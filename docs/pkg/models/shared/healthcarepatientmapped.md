# HealthcarePatientMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcarePatientMapped := shared.CreateHealthcarePatientMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcarePatientMapped := shared.CreateHealthcarePatientMappedStr(string{/* values here */})
```

### 

```go
healthcarePatientMapped := shared.CreateHealthcarePatientMappedNumber(float64{/* values here */})
```

### 

```go
healthcarePatientMapped := shared.CreateHealthcarePatientMappedBoolean(bool{/* values here */})
```

### 

```go
healthcarePatientMapped := shared.CreateHealthcarePatientMappedArrayOfHealthcarePatient5([]shared.HealthcarePatient5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcarePatientMapped.Type {
	case shared.HealthcarePatientMappedTypeMapOfAny:
		// healthcarePatientMapped.MapOfAny is populated
	case shared.HealthcarePatientMappedTypeStr:
		// healthcarePatientMapped.Str is populated
	case shared.HealthcarePatientMappedTypeNumber:
		// healthcarePatientMapped.Number is populated
	case shared.HealthcarePatientMappedTypeBoolean:
		// healthcarePatientMapped.Boolean is populated
	case shared.HealthcarePatientMappedTypeArrayOfHealthcarePatient5:
		// healthcarePatientMapped.ArrayOfHealthcarePatient5 is populated
}
```
