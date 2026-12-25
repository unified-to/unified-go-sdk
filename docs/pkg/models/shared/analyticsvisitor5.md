# AnalyticsVisitor5


## Supported Types

### AnalyticsVisitor1

```go
analyticsVisitor5 := shared.CreateAnalyticsVisitor5AnalyticsVisitor1(shared.AnalyticsVisitor1{/* values here */})
```

### 

```go
analyticsVisitor5 := shared.CreateAnalyticsVisitor5Str(string{/* values here */})
```

### 

```go
analyticsVisitor5 := shared.CreateAnalyticsVisitor5Number(float64{/* values here */})
```

### 

```go
analyticsVisitor5 := shared.CreateAnalyticsVisitor5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsVisitor5.Type {
	case shared.AnalyticsVisitor5TypeAnalyticsVisitor1:
		// analyticsVisitor5.AnalyticsVisitor1 is populated
	case shared.AnalyticsVisitor5TypeStr:
		// analyticsVisitor5.Str is populated
	case shared.AnalyticsVisitor5TypeNumber:
		// analyticsVisitor5.Number is populated
	case shared.AnalyticsVisitor5TypeBoolean:
		// analyticsVisitor5.Boolean is populated
}
```
