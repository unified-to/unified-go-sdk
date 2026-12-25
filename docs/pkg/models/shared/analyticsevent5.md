# AnalyticsEvent5


## Supported Types

### AnalyticsEvent1

```go
analyticsEvent5 := shared.CreateAnalyticsEvent5AnalyticsEvent1(shared.AnalyticsEvent1{/* values here */})
```

### 

```go
analyticsEvent5 := shared.CreateAnalyticsEvent5Str(string{/* values here */})
```

### 

```go
analyticsEvent5 := shared.CreateAnalyticsEvent5Number(float64{/* values here */})
```

### 

```go
analyticsEvent5 := shared.CreateAnalyticsEvent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsEvent5.Type {
	case shared.AnalyticsEvent5TypeAnalyticsEvent1:
		// analyticsEvent5.AnalyticsEvent1 is populated
	case shared.AnalyticsEvent5TypeStr:
		// analyticsEvent5.Str is populated
	case shared.AnalyticsEvent5TypeNumber:
		// analyticsEvent5.Number is populated
	case shared.AnalyticsEvent5TypeBoolean:
		// analyticsEvent5.Boolean is populated
}
```
