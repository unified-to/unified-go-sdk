# AffiliateConversion5


## Supported Types

### AffiliateConversion1

```go
affiliateConversion5 := shared.CreateAffiliateConversion5AffiliateConversion1(shared.AffiliateConversion1{/* values here */})
```

### 

```go
affiliateConversion5 := shared.CreateAffiliateConversion5Str(string{/* values here */})
```

### 

```go
affiliateConversion5 := shared.CreateAffiliateConversion5Number(float64{/* values here */})
```

### 

```go
affiliateConversion5 := shared.CreateAffiliateConversion5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateConversion5.Type {
	case shared.AffiliateConversion5TypeAffiliateConversion1:
		// affiliateConversion5.AffiliateConversion1 is populated
	case shared.AffiliateConversion5TypeStr:
		// affiliateConversion5.Str is populated
	case shared.AffiliateConversion5TypeNumber:
		// affiliateConversion5.Number is populated
	case shared.AffiliateConversion5TypeBoolean:
		// affiliateConversion5.Boolean is populated
}
```
