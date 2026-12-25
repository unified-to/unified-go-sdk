# AnalyticsVisitorMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
analyticsVisitorMapped := shared.CreateAnalyticsVisitorMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
analyticsVisitorMapped := shared.CreateAnalyticsVisitorMappedStr(string{/* values here */})
```

### 

```go
analyticsVisitorMapped := shared.CreateAnalyticsVisitorMappedNumber(float64{/* values here */})
```

### 

```go
analyticsVisitorMapped := shared.CreateAnalyticsVisitorMappedBoolean(bool{/* values here */})
```

### 

```go
analyticsVisitorMapped := shared.CreateAnalyticsVisitorMappedArrayOfAnalyticsVisitor5([]shared.AnalyticsVisitor5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsVisitorMapped.Type {
	case shared.AnalyticsVisitorMappedTypeMapOfAny:
		// analyticsVisitorMapped.MapOfAny is populated
	case shared.AnalyticsVisitorMappedTypeStr:
		// analyticsVisitorMapped.Str is populated
	case shared.AnalyticsVisitorMappedTypeNumber:
		// analyticsVisitorMapped.Number is populated
	case shared.AnalyticsVisitorMappedTypeBoolean:
		// analyticsVisitorMapped.Boolean is populated
	case shared.AnalyticsVisitorMappedTypeArrayOfAnalyticsVisitor5:
		// analyticsVisitorMapped.ArrayOfAnalyticsVisitor5 is populated
}
```
