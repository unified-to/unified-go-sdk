# PerformanceFeedback5


## Supported Types

### PerformanceFeedback1

```go
performanceFeedback5 := shared.CreatePerformanceFeedback5PerformanceFeedback1(shared.PerformanceFeedback1{/* values here */})
```

### 

```go
performanceFeedback5 := shared.CreatePerformanceFeedback5Str(string{/* values here */})
```

### 

```go
performanceFeedback5 := shared.CreatePerformanceFeedback5Number(float64{/* values here */})
```

### 

```go
performanceFeedback5 := shared.CreatePerformanceFeedback5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceFeedback5.Type {
	case shared.PerformanceFeedback5TypePerformanceFeedback1:
		// performanceFeedback5.PerformanceFeedback1 is populated
	case shared.PerformanceFeedback5TypeStr:
		// performanceFeedback5.Str is populated
	case shared.PerformanceFeedback5TypeNumber:
		// performanceFeedback5.Number is populated
	case shared.PerformanceFeedback5TypeBoolean:
		// performanceFeedback5.Boolean is populated
}
```
