# AnalyticsProperty5


## Supported Types

### AnalyticsProperty1

```go
analyticsProperty5 := shared.CreateAnalyticsProperty5AnalyticsProperty1(shared.AnalyticsProperty1{/* values here */})
```

### 

```go
analyticsProperty5 := shared.CreateAnalyticsProperty5Str(string{/* values here */})
```

### 

```go
analyticsProperty5 := shared.CreateAnalyticsProperty5Number(float64{/* values here */})
```

### 

```go
analyticsProperty5 := shared.CreateAnalyticsProperty5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsProperty5.Type {
	case shared.AnalyticsProperty5TypeAnalyticsProperty1:
		// analyticsProperty5.AnalyticsProperty1 is populated
	case shared.AnalyticsProperty5TypeStr:
		// analyticsProperty5.Str is populated
	case shared.AnalyticsProperty5TypeNumber:
		// analyticsProperty5.Number is populated
	case shared.AnalyticsProperty5TypeBoolean:
		// analyticsProperty5.Boolean is populated
}
```
