# MarketingCampaign5


## Supported Types

### MarketingCampaign1

```go
marketingCampaign5 := shared.CreateMarketingCampaign5MarketingCampaign1(shared.MarketingCampaign1{/* values here */})
```

### 

```go
marketingCampaign5 := shared.CreateMarketingCampaign5Str(string{/* values here */})
```

### 

```go
marketingCampaign5 := shared.CreateMarketingCampaign5Number(float64{/* values here */})
```

### 

```go
marketingCampaign5 := shared.CreateMarketingCampaign5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingCampaign5.Type {
	case shared.MarketingCampaign5TypeMarketingCampaign1:
		// marketingCampaign5.MarketingCampaign1 is populated
	case shared.MarketingCampaign5TypeStr:
		// marketingCampaign5.Str is populated
	case shared.MarketingCampaign5TypeNumber:
		// marketingCampaign5.Number is populated
	case shared.MarketingCampaign5TypeBoolean:
		// marketingCampaign5.Boolean is populated
}
```
