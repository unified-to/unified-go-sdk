# HealthcareGoalMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareGoalMapped := shared.CreateHealthcareGoalMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareGoalMapped := shared.CreateHealthcareGoalMappedStr(string{/* values here */})
```

### 

```go
healthcareGoalMapped := shared.CreateHealthcareGoalMappedNumber(float64{/* values here */})
```

### 

```go
healthcareGoalMapped := shared.CreateHealthcareGoalMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareGoalMapped := shared.CreateHealthcareGoalMappedArrayOfHealthcareGoal5([]shared.HealthcareGoal5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareGoalMapped.Type {
	case shared.HealthcareGoalMappedTypeMapOfAny:
		// healthcareGoalMapped.MapOfAny is populated
	case shared.HealthcareGoalMappedTypeStr:
		// healthcareGoalMapped.Str is populated
	case shared.HealthcareGoalMappedTypeNumber:
		// healthcareGoalMapped.Number is populated
	case shared.HealthcareGoalMappedTypeBoolean:
		// healthcareGoalMapped.Boolean is populated
	case shared.HealthcareGoalMappedTypeArrayOfHealthcareGoal5:
		// healthcareGoalMapped.ArrayOfHealthcareGoal5 is populated
}
```
