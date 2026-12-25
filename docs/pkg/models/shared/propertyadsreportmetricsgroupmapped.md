# PropertyAdsReportMetricsGroupMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyAdsReportMetricsGroupMapped := shared.CreatePropertyAdsReportMetricsGroupMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroupMapped := shared.CreatePropertyAdsReportMetricsGroupMappedStr(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroupMapped := shared.CreatePropertyAdsReportMetricsGroupMappedNumber(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroupMapped := shared.CreatePropertyAdsReportMetricsGroupMappedBoolean(bool{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroupMapped := shared.CreatePropertyAdsReportMetricsGroupMappedArrayOfPropertyAdsReportMetricsGroup5([]shared.PropertyAdsReportMetricsGroup5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsGroupMapped.Type {
	case shared.PropertyAdsReportMetricsGroupMappedTypeMapOfAny:
		// propertyAdsReportMetricsGroupMapped.MapOfAny is populated
	case shared.PropertyAdsReportMetricsGroupMappedTypeStr:
		// propertyAdsReportMetricsGroupMapped.Str is populated
	case shared.PropertyAdsReportMetricsGroupMappedTypeNumber:
		// propertyAdsReportMetricsGroupMapped.Number is populated
	case shared.PropertyAdsReportMetricsGroupMappedTypeBoolean:
		// propertyAdsReportMetricsGroupMapped.Boolean is populated
	case shared.PropertyAdsReportMetricsGroupMappedTypeArrayOfPropertyAdsReportMetricsGroup5:
		// propertyAdsReportMetricsGroupMapped.ArrayOfPropertyAdsReportMetricsGroup5 is populated
}
```
