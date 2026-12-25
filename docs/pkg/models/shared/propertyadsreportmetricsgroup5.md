# PropertyAdsReportMetricsGroup5


## Supported Types

### PropertyAdsReportMetricsGroup1

```go
propertyAdsReportMetricsGroup5 := shared.CreatePropertyAdsReportMetricsGroup5PropertyAdsReportMetricsGroup1(shared.PropertyAdsReportMetricsGroup1{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroup5 := shared.CreatePropertyAdsReportMetricsGroup5Str(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroup5 := shared.CreatePropertyAdsReportMetricsGroup5Number(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsGroup5 := shared.CreatePropertyAdsReportMetricsGroup5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsGroup5.Type {
	case shared.PropertyAdsReportMetricsGroup5TypePropertyAdsReportMetricsGroup1:
		// propertyAdsReportMetricsGroup5.PropertyAdsReportMetricsGroup1 is populated
	case shared.PropertyAdsReportMetricsGroup5TypeStr:
		// propertyAdsReportMetricsGroup5.Str is populated
	case shared.PropertyAdsReportMetricsGroup5TypeNumber:
		// propertyAdsReportMetricsGroup5.Number is populated
	case shared.PropertyAdsReportMetricsGroup5TypeBoolean:
		// propertyAdsReportMetricsGroup5.Boolean is populated
}
```
