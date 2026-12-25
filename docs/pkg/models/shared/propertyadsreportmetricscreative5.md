# PropertyAdsReportMetricsCreative5


## Supported Types

### PropertyAdsReportMetricsCreative1

```go
propertyAdsReportMetricsCreative5 := shared.CreatePropertyAdsReportMetricsCreative5PropertyAdsReportMetricsCreative1(shared.PropertyAdsReportMetricsCreative1{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreative5 := shared.CreatePropertyAdsReportMetricsCreative5Str(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreative5 := shared.CreatePropertyAdsReportMetricsCreative5Number(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsCreative5 := shared.CreatePropertyAdsReportMetricsCreative5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsCreative5.Type {
	case shared.PropertyAdsReportMetricsCreative5TypePropertyAdsReportMetricsCreative1:
		// propertyAdsReportMetricsCreative5.PropertyAdsReportMetricsCreative1 is populated
	case shared.PropertyAdsReportMetricsCreative5TypeStr:
		// propertyAdsReportMetricsCreative5.Str is populated
	case shared.PropertyAdsReportMetricsCreative5TypeNumber:
		// propertyAdsReportMetricsCreative5.Number is populated
	case shared.PropertyAdsReportMetricsCreative5TypeBoolean:
		// propertyAdsReportMetricsCreative5.Boolean is populated
}
```
