# AnalyticsSession5


## Supported Types

### AnalyticsSession1

```go
analyticsSession5 := shared.CreateAnalyticsSession5AnalyticsSession1(shared.AnalyticsSession1{/* values here */})
```

### 

```go
analyticsSession5 := shared.CreateAnalyticsSession5Str(string{/* values here */})
```

### 

```go
analyticsSession5 := shared.CreateAnalyticsSession5Number(float64{/* values here */})
```

### 

```go
analyticsSession5 := shared.CreateAnalyticsSession5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsSession5.Type {
	case shared.AnalyticsSession5TypeAnalyticsSession1:
		// analyticsSession5.AnalyticsSession1 is populated
	case shared.AnalyticsSession5TypeStr:
		// analyticsSession5.Str is populated
	case shared.AnalyticsSession5TypeNumber:
		// analyticsSession5.Number is populated
	case shared.AnalyticsSession5TypeBoolean:
		// analyticsSession5.Boolean is populated
}
```
