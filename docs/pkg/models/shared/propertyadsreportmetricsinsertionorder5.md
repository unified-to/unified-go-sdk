# PropertyAdsReportMetricsInsertionorder5


## Supported Types

### PropertyAdsReportMetricsInsertionorder1

```go
propertyAdsReportMetricsInsertionorder5 := shared.CreatePropertyAdsReportMetricsInsertionorder5PropertyAdsReportMetricsInsertionorder1(shared.PropertyAdsReportMetricsInsertionorder1{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorder5 := shared.CreatePropertyAdsReportMetricsInsertionorder5Str(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorder5 := shared.CreatePropertyAdsReportMetricsInsertionorder5Number(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsInsertionorder5 := shared.CreatePropertyAdsReportMetricsInsertionorder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsInsertionorder5.Type {
	case shared.PropertyAdsReportMetricsInsertionorder5TypePropertyAdsReportMetricsInsertionorder1:
		// propertyAdsReportMetricsInsertionorder5.PropertyAdsReportMetricsInsertionorder1 is populated
	case shared.PropertyAdsReportMetricsInsertionorder5TypeStr:
		// propertyAdsReportMetricsInsertionorder5.Str is populated
	case shared.PropertyAdsReportMetricsInsertionorder5TypeNumber:
		// propertyAdsReportMetricsInsertionorder5.Number is populated
	case shared.PropertyAdsReportMetricsInsertionorder5TypeBoolean:
		// propertyAdsReportMetricsInsertionorder5.Boolean is populated
}
```
