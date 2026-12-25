# PerformanceGoalMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
performanceGoalMapped := shared.CreatePerformanceGoalMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
performanceGoalMapped := shared.CreatePerformanceGoalMappedStr(string{/* values here */})
```

### 

```go
performanceGoalMapped := shared.CreatePerformanceGoalMappedNumber(float64{/* values here */})
```

### 

```go
performanceGoalMapped := shared.CreatePerformanceGoalMappedBoolean(bool{/* values here */})
```

### 

```go
performanceGoalMapped := shared.CreatePerformanceGoalMappedArrayOfPerformanceGoal5([]shared.PerformanceGoal5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceGoalMapped.Type {
	case shared.PerformanceGoalMappedTypeMapOfAny:
		// performanceGoalMapped.MapOfAny is populated
	case shared.PerformanceGoalMappedTypeStr:
		// performanceGoalMapped.Str is populated
	case shared.PerformanceGoalMappedTypeNumber:
		// performanceGoalMapped.Number is populated
	case shared.PerformanceGoalMappedTypeBoolean:
		// performanceGoalMapped.Boolean is populated
	case shared.PerformanceGoalMappedTypeArrayOfPerformanceGoal5:
		// performanceGoalMapped.ArrayOfPerformanceGoal5 is populated
}
```
