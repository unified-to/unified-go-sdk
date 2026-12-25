# HealthcareLocationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareLocationMapped := shared.CreateHealthcareLocationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareLocationMapped := shared.CreateHealthcareLocationMappedStr(string{/* values here */})
```

### 

```go
healthcareLocationMapped := shared.CreateHealthcareLocationMappedNumber(float64{/* values here */})
```

### 

```go
healthcareLocationMapped := shared.CreateHealthcareLocationMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareLocationMapped := shared.CreateHealthcareLocationMappedArrayOfHealthcareLocation5([]shared.HealthcareLocation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareLocationMapped.Type {
	case shared.HealthcareLocationMappedTypeMapOfAny:
		// healthcareLocationMapped.MapOfAny is populated
	case shared.HealthcareLocationMappedTypeStr:
		// healthcareLocationMapped.Str is populated
	case shared.HealthcareLocationMappedTypeNumber:
		// healthcareLocationMapped.Number is populated
	case shared.HealthcareLocationMappedTypeBoolean:
		// healthcareLocationMapped.Boolean is populated
	case shared.HealthcareLocationMappedTypeArrayOfHealthcareLocation5:
		// healthcareLocationMapped.ArrayOfHealthcareLocation5 is populated
}
```
