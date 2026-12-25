# PerformanceFeedbackMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
performanceFeedbackMapped := shared.CreatePerformanceFeedbackMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
performanceFeedbackMapped := shared.CreatePerformanceFeedbackMappedStr(string{/* values here */})
```

### 

```go
performanceFeedbackMapped := shared.CreatePerformanceFeedbackMappedNumber(float64{/* values here */})
```

### 

```go
performanceFeedbackMapped := shared.CreatePerformanceFeedbackMappedBoolean(bool{/* values here */})
```

### 

```go
performanceFeedbackMapped := shared.CreatePerformanceFeedbackMappedArrayOfPerformanceFeedback5([]shared.PerformanceFeedback5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceFeedbackMapped.Type {
	case shared.PerformanceFeedbackMappedTypeMapOfAny:
		// performanceFeedbackMapped.MapOfAny is populated
	case shared.PerformanceFeedbackMappedTypeStr:
		// performanceFeedbackMapped.Str is populated
	case shared.PerformanceFeedbackMappedTypeNumber:
		// performanceFeedbackMapped.Number is populated
	case shared.PerformanceFeedbackMappedTypeBoolean:
		// performanceFeedbackMapped.Boolean is populated
	case shared.PerformanceFeedbackMappedTypeArrayOfPerformanceFeedback5:
		// performanceFeedbackMapped.ArrayOfPerformanceFeedback5 is populated
}
```
