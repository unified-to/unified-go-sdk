# MarketingMemberMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
marketingMemberMapped := shared.CreateMarketingMemberMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
marketingMemberMapped := shared.CreateMarketingMemberMappedStr(string{/* values here */})
```

### 

```go
marketingMemberMapped := shared.CreateMarketingMemberMappedNumber(float64{/* values here */})
```

### 

```go
marketingMemberMapped := shared.CreateMarketingMemberMappedBoolean(bool{/* values here */})
```

### 

```go
marketingMemberMapped := shared.CreateMarketingMemberMappedArrayOfMarketingMember5([]shared.MarketingMember5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingMemberMapped.Type {
	case shared.MarketingMemberMappedTypeMapOfAny:
		// marketingMemberMapped.MapOfAny is populated
	case shared.MarketingMemberMappedTypeStr:
		// marketingMemberMapped.Str is populated
	case shared.MarketingMemberMappedTypeNumber:
		// marketingMemberMapped.Number is populated
	case shared.MarketingMemberMappedTypeBoolean:
		// marketingMemberMapped.Boolean is populated
	case shared.MarketingMemberMappedTypeArrayOfMarketingMember5:
		// marketingMemberMapped.ArrayOfMarketingMember5 is populated
}
```
