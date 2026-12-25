# AdsCampaignMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsCampaignMapped := shared.CreateAdsCampaignMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsCampaignMapped := shared.CreateAdsCampaignMappedStr(string{/* values here */})
```

### 

```go
adsCampaignMapped := shared.CreateAdsCampaignMappedNumber(float64{/* values here */})
```

### 

```go
adsCampaignMapped := shared.CreateAdsCampaignMappedBoolean(bool{/* values here */})
```

### 

```go
adsCampaignMapped := shared.CreateAdsCampaignMappedArrayOfAdsCampaign5([]shared.AdsCampaign5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsCampaignMapped.Type {
	case shared.AdsCampaignMappedTypeMapOfAny:
		// adsCampaignMapped.MapOfAny is populated
	case shared.AdsCampaignMappedTypeStr:
		// adsCampaignMapped.Str is populated
	case shared.AdsCampaignMappedTypeNumber:
		// adsCampaignMapped.Number is populated
	case shared.AdsCampaignMappedTypeBoolean:
		// adsCampaignMapped.Boolean is populated
	case shared.AdsCampaignMappedTypeArrayOfAdsCampaign5:
		// adsCampaignMapped.ArrayOfAdsCampaign5 is populated
}
```
