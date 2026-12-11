# AffiliateMetadata5


## Supported Types

### AffiliateMetadata1

```go
affiliateMetadata5 := shared.CreateAffiliateMetadata5AffiliateMetadata1(shared.AffiliateMetadata1{/* values here */})
```

### 

```go
affiliateMetadata5 := shared.CreateAffiliateMetadata5Str(string{/* values here */})
```

### 

```go
affiliateMetadata5 := shared.CreateAffiliateMetadata5Number(float64{/* values here */})
```

### 

```go
affiliateMetadata5 := shared.CreateAffiliateMetadata5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateMetadata5.Type {
	case shared.AffiliateMetadata5TypeAffiliateMetadata1:
		// affiliateMetadata5.AffiliateMetadata1 is populated
	case shared.AffiliateMetadata5TypeStr:
		// affiliateMetadata5.Str is populated
	case shared.AffiliateMetadata5TypeNumber:
		// affiliateMetadata5.Number is populated
	case shared.AffiliateMetadata5TypeBoolean:
		// affiliateMetadata5.Boolean is populated
}
```
