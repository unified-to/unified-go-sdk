# HealthcareConditionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareConditionMapped := shared.CreateHealthcareConditionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareConditionMapped := shared.CreateHealthcareConditionMappedStr(string{/* values here */})
```

### 

```go
healthcareConditionMapped := shared.CreateHealthcareConditionMappedNumber(float64{/* values here */})
```

### 

```go
healthcareConditionMapped := shared.CreateHealthcareConditionMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareConditionMapped := shared.CreateHealthcareConditionMappedArrayOfHealthcareCondition5([]shared.HealthcareCondition5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareConditionMapped.Type {
	case shared.HealthcareConditionMappedTypeMapOfAny:
		// healthcareConditionMapped.MapOfAny is populated
	case shared.HealthcareConditionMappedTypeStr:
		// healthcareConditionMapped.Str is populated
	case shared.HealthcareConditionMappedTypeNumber:
		// healthcareConditionMapped.Number is populated
	case shared.HealthcareConditionMappedTypeBoolean:
		// healthcareConditionMapped.Boolean is populated
	case shared.HealthcareConditionMappedTypeArrayOfHealthcareCondition5:
		// healthcareConditionMapped.ArrayOfHealthcareCondition5 is populated
}
```
