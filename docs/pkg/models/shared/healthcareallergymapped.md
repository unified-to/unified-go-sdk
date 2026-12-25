# HealthcareAllergyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareAllergyMapped := shared.CreateHealthcareAllergyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareAllergyMapped := shared.CreateHealthcareAllergyMappedStr(string{/* values here */})
```

### 

```go
healthcareAllergyMapped := shared.CreateHealthcareAllergyMappedNumber(float64{/* values here */})
```

### 

```go
healthcareAllergyMapped := shared.CreateHealthcareAllergyMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareAllergyMapped := shared.CreateHealthcareAllergyMappedArrayOfHealthcareAllergy5([]shared.HealthcareAllergy5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareAllergyMapped.Type {
	case shared.HealthcareAllergyMappedTypeMapOfAny:
		// healthcareAllergyMapped.MapOfAny is populated
	case shared.HealthcareAllergyMappedTypeStr:
		// healthcareAllergyMapped.Str is populated
	case shared.HealthcareAllergyMappedTypeNumber:
		// healthcareAllergyMapped.Number is populated
	case shared.HealthcareAllergyMappedTypeBoolean:
		// healthcareAllergyMapped.Boolean is populated
	case shared.HealthcareAllergyMappedTypeArrayOfHealthcareAllergy5:
		// healthcareAllergyMapped.ArrayOfHealthcareAllergy5 is populated
}
```
