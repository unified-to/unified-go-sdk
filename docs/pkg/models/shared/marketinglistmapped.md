# MarketingListMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
marketingListMapped := shared.CreateMarketingListMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
marketingListMapped := shared.CreateMarketingListMappedStr(string{/* values here */})
```

### 

```go
marketingListMapped := shared.CreateMarketingListMappedNumber(float64{/* values here */})
```

### 

```go
marketingListMapped := shared.CreateMarketingListMappedBoolean(bool{/* values here */})
```

### 

```go
marketingListMapped := shared.CreateMarketingListMappedArrayOfMarketingList5([]shared.MarketingList5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingListMapped.Type {
	case shared.MarketingListMappedTypeMapOfAny:
		// marketingListMapped.MapOfAny is populated
	case shared.MarketingListMappedTypeStr:
		// marketingListMapped.Str is populated
	case shared.MarketingListMappedTypeNumber:
		// marketingListMapped.Number is populated
	case shared.MarketingListMappedTypeBoolean:
		// marketingListMapped.Boolean is populated
	case shared.MarketingListMappedTypeArrayOfMarketingList5:
		// marketingListMapped.ArrayOfMarketingList5 is populated
}
```
