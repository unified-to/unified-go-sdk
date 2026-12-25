# HealthcareReportMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareReportMapped := shared.CreateHealthcareReportMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareReportMapped := shared.CreateHealthcareReportMappedStr(string{/* values here */})
```

### 

```go
healthcareReportMapped := shared.CreateHealthcareReportMappedNumber(float64{/* values here */})
```

### 

```go
healthcareReportMapped := shared.CreateHealthcareReportMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareReportMapped := shared.CreateHealthcareReportMappedArrayOfHealthcareReport5([]shared.HealthcareReport5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareReportMapped.Type {
	case shared.HealthcareReportMappedTypeMapOfAny:
		// healthcareReportMapped.MapOfAny is populated
	case shared.HealthcareReportMappedTypeStr:
		// healthcareReportMapped.Str is populated
	case shared.HealthcareReportMappedTypeNumber:
		// healthcareReportMapped.Number is populated
	case shared.HealthcareReportMappedTypeBoolean:
		// healthcareReportMapped.Boolean is populated
	case shared.HealthcareReportMappedTypeArrayOfHealthcareReport5:
		// healthcareReportMapped.ArrayOfHealthcareReport5 is populated
}
```
