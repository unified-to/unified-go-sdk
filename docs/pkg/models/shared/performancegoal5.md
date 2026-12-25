# PerformanceGoal5


## Supported Types

### PerformanceGoal1

```go
performanceGoal5 := shared.CreatePerformanceGoal5PerformanceGoal1(shared.PerformanceGoal1{/* values here */})
```

### 

```go
performanceGoal5 := shared.CreatePerformanceGoal5Str(string{/* values here */})
```

### 

```go
performanceGoal5 := shared.CreatePerformanceGoal5Number(float64{/* values here */})
```

### 

```go
performanceGoal5 := shared.CreatePerformanceGoal5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceGoal5.Type {
	case shared.PerformanceGoal5TypePerformanceGoal1:
		// performanceGoal5.PerformanceGoal1 is populated
	case shared.PerformanceGoal5TypeStr:
		// performanceGoal5.Str is populated
	case shared.PerformanceGoal5TypeNumber:
		// performanceGoal5.Number is populated
	case shared.PerformanceGoal5TypeBoolean:
		// performanceGoal5.Boolean is populated
}
```
