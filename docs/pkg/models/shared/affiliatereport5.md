# AffiliateReport5


## Supported Types

### AffiliateReport1

```go
affiliateReport5 := shared.CreateAffiliateReport5AffiliateReport1(shared.AffiliateReport1{/* values here */})
```

### 

```go
affiliateReport5 := shared.CreateAffiliateReport5Str(string{/* values here */})
```

### 

```go
affiliateReport5 := shared.CreateAffiliateReport5Number(float64{/* values here */})
```

### 

```go
affiliateReport5 := shared.CreateAffiliateReport5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateReport5.Type {
	case shared.AffiliateReport5TypeAffiliateReport1:
		// affiliateReport5.AffiliateReport1 is populated
	case shared.AffiliateReport5TypeStr:
		// affiliateReport5.Str is populated
	case shared.AffiliateReport5TypeNumber:
		// affiliateReport5.Number is populated
	case shared.AffiliateReport5TypeBoolean:
		// affiliateReport5.Boolean is populated
}
```
