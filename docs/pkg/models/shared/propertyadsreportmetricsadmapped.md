# PropertyAdsReportMetricsAdMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyAdsReportMetricsAdMapped := shared.CreatePropertyAdsReportMetricsAdMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyAdsReportMetricsAdMapped := shared.CreatePropertyAdsReportMetricsAdMappedStr(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsAdMapped := shared.CreatePropertyAdsReportMetricsAdMappedNumber(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsAdMapped := shared.CreatePropertyAdsReportMetricsAdMappedBoolean(bool{/* values here */})
```

### 

```go
propertyAdsReportMetricsAdMapped := shared.CreatePropertyAdsReportMetricsAdMappedArrayOfPropertyAdsReportMetricsAd5([]shared.PropertyAdsReportMetricsAd5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsAdMapped.Type {
	case shared.PropertyAdsReportMetricsAdMappedTypeMapOfAny:
		// propertyAdsReportMetricsAdMapped.MapOfAny is populated
	case shared.PropertyAdsReportMetricsAdMappedTypeStr:
		// propertyAdsReportMetricsAdMapped.Str is populated
	case shared.PropertyAdsReportMetricsAdMappedTypeNumber:
		// propertyAdsReportMetricsAdMapped.Number is populated
	case shared.PropertyAdsReportMetricsAdMappedTypeBoolean:
		// propertyAdsReportMetricsAdMapped.Boolean is populated
	case shared.PropertyAdsReportMetricsAdMappedTypeArrayOfPropertyAdsReportMetricsAd5:
		// propertyAdsReportMetricsAdMapped.ArrayOfPropertyAdsReportMetricsAd5 is populated
}
```
