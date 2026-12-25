# AffiliatePartner5


## Supported Types

### AffiliatePartner1

```go
affiliatePartner5 := shared.CreateAffiliatePartner5AffiliatePartner1(shared.AffiliatePartner1{/* values here */})
```

### 

```go
affiliatePartner5 := shared.CreateAffiliatePartner5Str(string{/* values here */})
```

### 

```go
affiliatePartner5 := shared.CreateAffiliatePartner5Number(float64{/* values here */})
```

### 

```go
affiliatePartner5 := shared.CreateAffiliatePartner5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliatePartner5.Type {
	case shared.AffiliatePartner5TypeAffiliatePartner1:
		// affiliatePartner5.AffiliatePartner1 is populated
	case shared.AffiliatePartner5TypeStr:
		// affiliatePartner5.Str is populated
	case shared.AffiliatePartner5TypeNumber:
		// affiliatePartner5.Number is populated
	case shared.AffiliatePartner5TypeBoolean:
		// affiliatePartner5.Boolean is populated
}
```
