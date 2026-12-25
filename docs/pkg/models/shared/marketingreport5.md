# MarketingReport5


## Supported Types

### MarketingReport1

```go
marketingReport5 := shared.CreateMarketingReport5MarketingReport1(shared.MarketingReport1{/* values here */})
```

### 

```go
marketingReport5 := shared.CreateMarketingReport5Str(string{/* values here */})
```

### 

```go
marketingReport5 := shared.CreateMarketingReport5Number(float64{/* values here */})
```

### 

```go
marketingReport5 := shared.CreateMarketingReport5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingReport5.Type {
	case shared.MarketingReport5TypeMarketingReport1:
		// marketingReport5.MarketingReport1 is populated
	case shared.MarketingReport5TypeStr:
		// marketingReport5.Str is populated
	case shared.MarketingReport5TypeNumber:
		// marketingReport5.Number is populated
	case shared.MarketingReport5TypeBoolean:
		// marketingReport5.Boolean is populated
}
```
