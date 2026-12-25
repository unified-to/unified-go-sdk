# MarketingReportMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
marketingReportMapped := shared.CreateMarketingReportMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
marketingReportMapped := shared.CreateMarketingReportMappedStr(string{/* values here */})
```

### 

```go
marketingReportMapped := shared.CreateMarketingReportMappedNumber(float64{/* values here */})
```

### 

```go
marketingReportMapped := shared.CreateMarketingReportMappedBoolean(bool{/* values here */})
```

### 

```go
marketingReportMapped := shared.CreateMarketingReportMappedArrayOfMarketingReport5([]shared.MarketingReport5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingReportMapped.Type {
	case shared.MarketingReportMappedTypeMapOfAny:
		// marketingReportMapped.MapOfAny is populated
	case shared.MarketingReportMappedTypeStr:
		// marketingReportMapped.Str is populated
	case shared.MarketingReportMappedTypeNumber:
		// marketingReportMapped.Number is populated
	case shared.MarketingReportMappedTypeBoolean:
		// marketingReportMapped.Boolean is populated
	case shared.MarketingReportMappedTypeArrayOfMarketingReport5:
		// marketingReportMapped.ArrayOfMarketingReport5 is populated
}
```
