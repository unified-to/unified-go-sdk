# PerformanceCycle5


## Supported Types

### PerformanceCycle1

```go
performanceCycle5 := shared.CreatePerformanceCycle5PerformanceCycle1(shared.PerformanceCycle1{/* values here */})
```

### 

```go
performanceCycle5 := shared.CreatePerformanceCycle5Str(string{/* values here */})
```

### 

```go
performanceCycle5 := shared.CreatePerformanceCycle5Number(float64{/* values here */})
```

### 

```go
performanceCycle5 := shared.CreatePerformanceCycle5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceCycle5.Type {
	case shared.PerformanceCycle5TypePerformanceCycle1:
		// performanceCycle5.PerformanceCycle1 is populated
	case shared.PerformanceCycle5TypeStr:
		// performanceCycle5.Str is populated
	case shared.PerformanceCycle5TypeNumber:
		// performanceCycle5.Number is populated
	case shared.PerformanceCycle5TypeBoolean:
		// performanceCycle5.Boolean is populated
}
```
