# AnalyticsReportMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
analyticsReportMapped := shared.CreateAnalyticsReportMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
analyticsReportMapped := shared.CreateAnalyticsReportMappedStr(string{/* values here */})
```

### 

```go
analyticsReportMapped := shared.CreateAnalyticsReportMappedNumber(float64{/* values here */})
```

### 

```go
analyticsReportMapped := shared.CreateAnalyticsReportMappedBoolean(bool{/* values here */})
```

### 

```go
analyticsReportMapped := shared.CreateAnalyticsReportMappedArrayOfAnalyticsReport5([]shared.AnalyticsReport5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsReportMapped.Type {
	case shared.AnalyticsReportMappedTypeMapOfAny:
		// analyticsReportMapped.MapOfAny is populated
	case shared.AnalyticsReportMappedTypeStr:
		// analyticsReportMapped.Str is populated
	case shared.AnalyticsReportMappedTypeNumber:
		// analyticsReportMapped.Number is populated
	case shared.AnalyticsReportMappedTypeBoolean:
		// analyticsReportMapped.Boolean is populated
	case shared.AnalyticsReportMappedTypeArrayOfAnalyticsReport5:
		// analyticsReportMapped.ArrayOfAnalyticsReport5 is populated
}
```
