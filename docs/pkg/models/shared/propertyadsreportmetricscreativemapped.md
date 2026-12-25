# PropertyAdsReportMetricsCreativeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyAdsReportMetricsCreativeMapped := shared.CreatePropertyAdsReportMetricsCreativeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreativeMapped := shared.CreatePropertyAdsReportMetricsCreativeMappedStr(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreativeMapped := shared.CreatePropertyAdsReportMetricsCreativeMappedNumber(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreativeMapped := shared.CreatePropertyAdsReportMetricsCreativeMappedBoolean(bool{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreativeMapped := shared.CreatePropertyAdsReportMetricsCreativeMappedArrayOfPropertyAdsReportMetricsCreative5([]shared.PropertyAdsReportMetricsCreative5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsCreativeMapped.Type {
	case shared.PropertyAdsReportMetricsCreativeMappedTypeMapOfAny:
		// propertyAdsReportMetricsCreativeMapped.MapOfAny is populated
	case shared.PropertyAdsReportMetricsCreativeMappedTypeStr:
		// propertyAdsReportMetricsCreativeMapped.Str is populated
	case shared.PropertyAdsReportMetricsCreativeMappedTypeNumber:
		// propertyAdsReportMetricsCreativeMapped.Number is populated
	case shared.PropertyAdsReportMetricsCreativeMappedTypeBoolean:
		// propertyAdsReportMetricsCreativeMapped.Boolean is populated
	case shared.PropertyAdsReportMetricsCreativeMappedTypeArrayOfPropertyAdsReportMetricsCreative5:
		// propertyAdsReportMetricsCreativeMapped.ArrayOfPropertyAdsReportMetricsCreative5 is populated
}
```
