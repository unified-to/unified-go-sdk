# AnalyticsEventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
analyticsEventMapped := shared.CreateAnalyticsEventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
analyticsEventMapped := shared.CreateAnalyticsEventMappedStr(string{/* values here */})
```

### 

```go
analyticsEventMapped := shared.CreateAnalyticsEventMappedNumber(float64{/* values here */})
```

### 

```go
analyticsEventMapped := shared.CreateAnalyticsEventMappedBoolean(bool{/* values here */})
```

### 

```go
analyticsEventMapped := shared.CreateAnalyticsEventMappedArrayOfAnalyticsEvent5([]shared.AnalyticsEvent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsEventMapped.Type {
	case shared.AnalyticsEventMappedTypeMapOfAny:
		// analyticsEventMapped.MapOfAny is populated
	case shared.AnalyticsEventMappedTypeStr:
		// analyticsEventMapped.Str is populated
	case shared.AnalyticsEventMappedTypeNumber:
		// analyticsEventMapped.Number is populated
	case shared.AnalyticsEventMappedTypeBoolean:
		// analyticsEventMapped.Boolean is populated
	case shared.AnalyticsEventMappedTypeArrayOfAnalyticsEvent5:
		// analyticsEventMapped.ArrayOfAnalyticsEvent5 is populated
}
```
