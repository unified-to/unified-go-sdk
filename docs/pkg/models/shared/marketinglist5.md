# MarketingList5


## Supported Types

### MarketingList1

```go
marketingList5 := shared.CreateMarketingList5MarketingList1(shared.MarketingList1{/* values here */})
```

### 

```go
marketingList5 := shared.CreateMarketingList5Str(string{/* values here */})
```

### 

```go
marketingList5 := shared.CreateMarketingList5Number(float64{/* values here */})
```

### 

```go
marketingList5 := shared.CreateMarketingList5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingList5.Type {
	case shared.MarketingList5TypeMarketingList1:
		// marketingList5.MarketingList1 is populated
	case shared.MarketingList5TypeStr:
		// marketingList5.Str is populated
	case shared.MarketingList5TypeNumber:
		// marketingList5.Number is populated
	case shared.MarketingList5TypeBoolean:
		// marketingList5.Boolean is populated
}
```
