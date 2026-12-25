# HealthcareImmunizationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareImmunizationMapped := shared.CreateHealthcareImmunizationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareImmunizationMapped := shared.CreateHealthcareImmunizationMappedStr(string{/* values here */})
```

### 

```go
healthcareImmunizationMapped := shared.CreateHealthcareImmunizationMappedNumber(float64{/* values here */})
```

### 

```go
healthcareImmunizationMapped := shared.CreateHealthcareImmunizationMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareImmunizationMapped := shared.CreateHealthcareImmunizationMappedArrayOfHealthcareImmunization5([]shared.HealthcareImmunization5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareImmunizationMapped.Type {
	case shared.HealthcareImmunizationMappedTypeMapOfAny:
		// healthcareImmunizationMapped.MapOfAny is populated
	case shared.HealthcareImmunizationMappedTypeStr:
		// healthcareImmunizationMapped.Str is populated
	case shared.HealthcareImmunizationMappedTypeNumber:
		// healthcareImmunizationMapped.Number is populated
	case shared.HealthcareImmunizationMappedTypeBoolean:
		// healthcareImmunizationMapped.Boolean is populated
	case shared.HealthcareImmunizationMappedTypeArrayOfHealthcareImmunization5:
		// healthcareImmunizationMapped.ArrayOfHealthcareImmunization5 is populated
}
```
