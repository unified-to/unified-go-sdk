# PropertyAdsReportMetricsCampaign5


## Supported Types

### PropertyAdsReportMetricsCampaign1

```go
propertyAdsReportMetricsCampaign5 := shared.CreatePropertyAdsReportMetricsCampaign5PropertyAdsReportMetricsCampaign1(shared.PropertyAdsReportMetricsCampaign1{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaign5 := shared.CreatePropertyAdsReportMetricsCampaign5Str(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaign5 := shared.CreatePropertyAdsReportMetricsCampaign5Number(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaign5 := shared.CreatePropertyAdsReportMetricsCampaign5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsCampaign5.Type {
	case shared.PropertyAdsReportMetricsCampaign5TypePropertyAdsReportMetricsCampaign1:
		// propertyAdsReportMetricsCampaign5.PropertyAdsReportMetricsCampaign1 is populated
	case shared.PropertyAdsReportMetricsCampaign5TypeStr:
		// propertyAdsReportMetricsCampaign5.Str is populated
	case shared.PropertyAdsReportMetricsCampaign5TypeNumber:
		// propertyAdsReportMetricsCampaign5.Number is populated
	case shared.PropertyAdsReportMetricsCampaign5TypeBoolean:
		// propertyAdsReportMetricsCampaign5.Boolean is populated
}
```
