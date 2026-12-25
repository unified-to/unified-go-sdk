# HealthcarePractitionerMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcarePractitionerMapped := shared.CreateHealthcarePractitionerMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcarePractitionerMapped := shared.CreateHealthcarePractitionerMappedStr(string{/* values here */})
```

### 

```go
healthcarePractitionerMapped := shared.CreateHealthcarePractitionerMappedNumber(float64{/* values here */})
```

### 

```go
healthcarePractitionerMapped := shared.CreateHealthcarePractitionerMappedBoolean(bool{/* values here */})
```

### 

```go
healthcarePractitionerMapped := shared.CreateHealthcarePractitionerMappedArrayOfHealthcarePractitioner5([]shared.HealthcarePractitioner5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcarePractitionerMapped.Type {
	case shared.HealthcarePractitionerMappedTypeMapOfAny:
		// healthcarePractitionerMapped.MapOfAny is populated
	case shared.HealthcarePractitionerMappedTypeStr:
		// healthcarePractitionerMapped.Str is populated
	case shared.HealthcarePractitionerMappedTypeNumber:
		// healthcarePractitionerMapped.Number is populated
	case shared.HealthcarePractitionerMappedTypeBoolean:
		// healthcarePractitionerMapped.Boolean is populated
	case shared.HealthcarePractitionerMappedTypeArrayOfHealthcarePractitioner5:
		// healthcarePractitionerMapped.ArrayOfHealthcarePractitioner5 is populated
}
```
