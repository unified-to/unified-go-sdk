# PerformanceReviewMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
performanceReviewMapped := shared.CreatePerformanceReviewMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
performanceReviewMapped := shared.CreatePerformanceReviewMappedStr(string{/* values here */})
```

### 

```go
performanceReviewMapped := shared.CreatePerformanceReviewMappedNumber(float64{/* values here */})
```

### 

```go
performanceReviewMapped := shared.CreatePerformanceReviewMappedBoolean(bool{/* values here */})
```

### 

```go
performanceReviewMapped := shared.CreatePerformanceReviewMappedArrayOfPerformanceReview5([]shared.PerformanceReview5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch performanceReviewMapped.Type {
	case shared.PerformanceReviewMappedTypeMapOfAny:
		// performanceReviewMapped.MapOfAny is populated
	case shared.PerformanceReviewMappedTypeStr:
		// performanceReviewMapped.Str is populated
	case shared.PerformanceReviewMappedTypeNumber:
		// performanceReviewMapped.Number is populated
	case shared.PerformanceReviewMappedTypeBoolean:
		// performanceReviewMapped.Boolean is populated
	case shared.PerformanceReviewMappedTypeArrayOfPerformanceReview5:
		// performanceReviewMapped.ArrayOfPerformanceReview5 is populated
}
```
