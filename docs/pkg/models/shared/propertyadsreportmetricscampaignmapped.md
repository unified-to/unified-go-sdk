# PropertyAdsReportMetricsCampaignMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyAdsReportMetricsCampaignMapped := shared.CreatePropertyAdsReportMetricsCampaignMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaignMapped := shared.CreatePropertyAdsReportMetricsCampaignMappedStr(string{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaignMapped := shared.CreatePropertyAdsReportMetricsCampaignMappedNumber(float64{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaignMapped := shared.CreatePropertyAdsReportMetricsCampaignMappedBoolean(bool{/* values here */})
```

### 

```go
propertyAdsReportMetricsCampaignMapped := shared.CreatePropertyAdsReportMetricsCampaignMappedArrayOfPropertyAdsReportMetricsCampaign5([]shared.PropertyAdsReportMetricsCampaign5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAdsReportMetricsCampaignMapped.Type {
	case shared.PropertyAdsReportMetricsCampaignMappedTypeMapOfAny:
		// propertyAdsReportMetricsCampaignMapped.MapOfAny is populated
	case shared.PropertyAdsReportMetricsCampaignMappedTypeStr:
		// propertyAdsReportMetricsCampaignMapped.Str is populated
	case shared.PropertyAdsReportMetricsCampaignMappedTypeNumber:
		// propertyAdsReportMetricsCampaignMapped.Number is populated
	case shared.PropertyAdsReportMetricsCampaignMappedTypeBoolean:
		// propertyAdsReportMetricsCampaignMapped.Boolean is populated
	case shared.PropertyAdsReportMetricsCampaignMappedTypeArrayOfPropertyAdsReportMetricsCampaign5:
		// propertyAdsReportMetricsCampaignMapped.ArrayOfPropertyAdsReportMetricsCampaign5 is populated
}
```
