# AnalyticsSessionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
analyticsSessionMapped := shared.CreateAnalyticsSessionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
analyticsSessionMapped := shared.CreateAnalyticsSessionMappedStr(string{/* values here */})
```

### 

```go
analyticsSessionMapped := shared.CreateAnalyticsSessionMappedNumber(float64{/* values here */})
```

### 

```go
analyticsSessionMapped := shared.CreateAnalyticsSessionMappedBoolean(bool{/* values here */})
```

### 

```go
analyticsSessionMapped := shared.CreateAnalyticsSessionMappedArrayOfAnalyticsSession5([]shared.AnalyticsSession5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsSessionMapped.Type {
	case shared.AnalyticsSessionMappedTypeMapOfAny:
		// analyticsSessionMapped.MapOfAny is populated
	case shared.AnalyticsSessionMappedTypeStr:
		// analyticsSessionMapped.Str is populated
	case shared.AnalyticsSessionMappedTypeNumber:
		// analyticsSessionMapped.Number is populated
	case shared.AnalyticsSessionMappedTypeBoolean:
		// analyticsSessionMapped.Boolean is populated
	case shared.AnalyticsSessionMappedTypeArrayOfAnalyticsSession5:
		// analyticsSessionMapped.ArrayOfAnalyticsSession5 is populated
}
```
