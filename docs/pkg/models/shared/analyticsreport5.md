# AnalyticsReport5


## Supported Types

### AnalyticsReport1

```go
analyticsReport5 := shared.CreateAnalyticsReport5AnalyticsReport1(shared.AnalyticsReport1{/* values here */})
```

### 

```go
analyticsReport5 := shared.CreateAnalyticsReport5Str(string{/* values here */})
```

### 

```go
analyticsReport5 := shared.CreateAnalyticsReport5Number(float64{/* values here */})
```

### 

```go
analyticsReport5 := shared.CreateAnalyticsReport5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsReport5.Type {
	case shared.AnalyticsReport5TypeAnalyticsReport1:
		// analyticsReport5.AnalyticsReport1 is populated
	case shared.AnalyticsReport5TypeStr:
		// analyticsReport5.Str is populated
	case shared.AnalyticsReport5TypeNumber:
		// analyticsReport5.Number is populated
	case shared.AnalyticsReport5TypeBoolean:
		// analyticsReport5.Boolean is populated
}
```
