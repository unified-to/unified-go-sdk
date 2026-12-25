# PerformanceCycleMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
performanceCycleMapped := shared.CreatePerformanceCycleMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
performanceCycleMapped := shared.CreatePerformanceCycleMappedStr(string{/* values here */})
```

### 

```go
performanceCycleMapped := shared.CreatePerformanceCycleMappedNumber(float64{/* values here */})
```

### 

```go
performanceCycleMapped := shared.CreatePerformanceCycleMappedBoolean(bool{/* values here */})
```

### 

```go
performanceCycleMapped := shared.CreatePerformanceCycleMappedArrayOfPerformanceCycle5([]shared.PerformanceCycle5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceCycleMapped.Type {
	case shared.PerformanceCycleMappedTypeMapOfAny:
		// performanceCycleMapped.MapOfAny is populated
	case shared.PerformanceCycleMappedTypeStr:
		// performanceCycleMapped.Str is populated
	case shared.PerformanceCycleMappedTypeNumber:
		// performanceCycleMapped.Number is populated
	case shared.PerformanceCycleMappedTypeBoolean:
		// performanceCycleMapped.Boolean is populated
	case shared.PerformanceCycleMappedTypeArrayOfPerformanceCycle5:
		// performanceCycleMapped.ArrayOfPerformanceCycle5 is populated
}
```
