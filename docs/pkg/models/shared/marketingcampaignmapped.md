# MarketingCampaignMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
marketingCampaignMapped := shared.CreateMarketingCampaignMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
marketingCampaignMapped := shared.CreateMarketingCampaignMappedStr(string{/* values here */})
```

### 

```go
marketingCampaignMapped := shared.CreateMarketingCampaignMappedNumber(float64{/* values here */})
```

### 

```go
marketingCampaignMapped := shared.CreateMarketingCampaignMappedBoolean(bool{/* values here */})
```

### 

```go
marketingCampaignMapped := shared.CreateMarketingCampaignMappedArrayOfMarketingCampaign5([]shared.MarketingCampaign5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingCampaignMapped.Type {
	case shared.MarketingCampaignMappedTypeMapOfAny:
		// marketingCampaignMapped.MapOfAny is populated
	case shared.MarketingCampaignMappedTypeStr:
		// marketingCampaignMapped.Str is populated
	case shared.MarketingCampaignMappedTypeNumber:
		// marketingCampaignMapped.Number is populated
	case shared.MarketingCampaignMappedTypeBoolean:
		// marketingCampaignMapped.Boolean is populated
	case shared.MarketingCampaignMappedTypeArrayOfMarketingCampaign5:
		// marketingCampaignMapped.ArrayOfMarketingCampaign5 is populated
}
```
