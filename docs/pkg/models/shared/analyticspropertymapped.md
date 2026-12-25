# AnalyticsPropertyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
analyticsPropertyMapped := shared.CreateAnalyticsPropertyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
analyticsPropertyMapped := shared.CreateAnalyticsPropertyMappedStr(string{/* values here */})
```

### 

```go
analyticsPropertyMapped := shared.CreateAnalyticsPropertyMappedNumber(float64{/* values here */})
```

### 

```go
analyticsPropertyMapped := shared.CreateAnalyticsPropertyMappedBoolean(bool{/* values here */})
```

### 

```go
analyticsPropertyMapped := shared.CreateAnalyticsPropertyMappedArrayOfAnalyticsProperty5([]shared.AnalyticsProperty5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch analyticsPropertyMapped.Type {
	case shared.AnalyticsPropertyMappedTypeMapOfAny:
		// analyticsPropertyMapped.MapOfAny is populated
	case shared.AnalyticsPropertyMappedTypeStr:
		// analyticsPropertyMapped.Str is populated
	case shared.AnalyticsPropertyMappedTypeNumber:
		// analyticsPropertyMapped.Number is populated
	case shared.AnalyticsPropertyMappedTypeBoolean:
		// analyticsPropertyMapped.Boolean is populated
	case shared.AnalyticsPropertyMappedTypeArrayOfAnalyticsProperty5:
		// analyticsPropertyMapped.ArrayOfAnalyticsProperty5 is populated
}
```
