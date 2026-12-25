# PropertyAdsReportMetricsInsertionorderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyAdsReportMetricsInsertionorderMapped := shared.CreatePropertyAdsReportMetricsInsertionorderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorderMapped := shared.CreatePropertyAdsReportMetricsInsertionorderMappedStr(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorderMapped := shared.CreatePropertyAdsReportMetricsInsertionorderMappedNumber(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorderMapped := shared.CreatePropertyAdsReportMetricsInsertionorderMappedBoolean(bool{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorderMapped := shared.CreatePropertyAdsReportMetricsInsertionorderMappedArrayOfPropertyAdsReportMetricsInsertionorder5([]shared.PropertyAdsReportMetricsInsertionorder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsInsertionorderMapped.Type {
	case shared.PropertyAdsReportMetricsInsertionorderMappedTypeMapOfAny:
		// propertyAdsReportMetricsInsertionorderMapped.MapOfAny is populated
	case shared.PropertyAdsReportMetricsInsertionorderMappedTypeStr:
		// propertyAdsReportMetricsInsertionorderMapped.Str is populated
	case shared.PropertyAdsReportMetricsInsertionorderMappedTypeNumber:
		// propertyAdsReportMetricsInsertionorderMapped.Number is populated
	case shared.PropertyAdsReportMetricsInsertionorderMappedTypeBoolean:
		// propertyAdsReportMetricsInsertionorderMapped.Boolean is populated
	case shared.PropertyAdsReportMetricsInsertionorderMappedTypeArrayOfPropertyAdsReportMetricsInsertionorder5:
		// propertyAdsReportMetricsInsertionorderMapped.ArrayOfPropertyAdsReportMetricsInsertionorder5 is populated
}
```
