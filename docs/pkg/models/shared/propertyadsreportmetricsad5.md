# PropertyAdsReportMetricsAd5


## Supported Types

### PropertyAdsReportMetricsAd1

```go
propertyAdsReportMetricsAd5 := shared.CreatePropertyAdsReportMetricsAd5PropertyAdsReportMetricsAd1(shared.PropertyAdsReportMetricsAd1{/* values here */})
```

### 

```go
propertyAdsReportMetricsAd5 := shared.CreatePropertyAdsReportMetricsAd5Str(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsAd5 := shared.CreatePropertyAdsReportMetricsAd5Number(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsAd5 := shared.CreatePropertyAdsReportMetricsAd5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsAd5.Type {
	case shared.PropertyAdsReportMetricsAd5TypePropertyAdsReportMetricsAd1:
		// propertyAdsReportMetricsAd5.PropertyAdsReportMetricsAd1 is populated
	case shared.PropertyAdsReportMetricsAd5TypeStr:
		// propertyAdsReportMetricsAd5.Str is populated
	case shared.PropertyAdsReportMetricsAd5TypeNumber:
		// propertyAdsReportMetricsAd5.Number is populated
	case shared.PropertyAdsReportMetricsAd5TypeBoolean:
		// propertyAdsReportMetricsAd5.Boolean is populated
}
```
