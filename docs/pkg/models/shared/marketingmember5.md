# MarketingMember5


## Supported Types

### MarketingMember1

```go
marketingMember5 := shared.CreateMarketingMember5MarketingMember1(shared.MarketingMember1{/* values here */})
```

### 

```go
marketingMember5 := shared.CreateMarketingMember5Str(string{/* values here */})
```

### 

```go
marketingMember5 := shared.CreateMarketingMember5Number(float64{/* values here */})
```

### 

```go
marketingMember5 := shared.CreateMarketingMember5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch marketingMember5.Type {
	case shared.MarketingMember5TypeMarketingMember1:
		// marketingMember5.MarketingMember1 is populated
	case shared.MarketingMember5TypeStr:
		// marketingMember5.Str is populated
	case shared.MarketingMember5TypeNumber:
		// marketingMember5.Number is populated
	case shared.MarketingMember5TypeBoolean:
		// marketingMember5.Boolean is populated
}
```
