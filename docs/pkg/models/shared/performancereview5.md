# PerformanceReview5


## Supported Types

### PerformanceReview1

```go
performanceReview5 := shared.CreatePerformanceReview5PerformanceReview1(shared.PerformanceReview1{/* values here */})
```

### 

```go
performanceReview5 := shared.CreatePerformanceReview5Str(string{/* values here */})
```

### 

```go
performanceReview5 := shared.CreatePerformanceReview5Number(float64{/* values here */})
```

### 

```go
performanceReview5 := shared.CreatePerformanceReview5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceReview5.Type {
	case shared.PerformanceReview5TypePerformanceReview1:
		// performanceReview5.PerformanceReview1 is populated
	case shared.PerformanceReview5TypeStr:
		// performanceReview5.Str is populated
	case shared.PerformanceReview5TypeNumber:
		// performanceReview5.Number is populated
	case shared.PerformanceReview5TypeBoolean:
		// performanceReview5.Boolean is populated
}
```
