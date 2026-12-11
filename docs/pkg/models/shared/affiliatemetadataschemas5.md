# AffiliateMetadataSchemas5


## Supported Types

### AffiliateMetadataSchemas1

```go
affiliateMetadataSchemas5 := shared.CreateAffiliateMetadataSchemas5AffiliateMetadataSchemas1(shared.AffiliateMetadataSchemas1{/* values here */})
```

### 

```go
affiliateMetadataSchemas5 := shared.CreateAffiliateMetadataSchemas5Str(string{/* values here */})
```

### 

```go
affiliateMetadataSchemas5 := shared.CreateAffiliateMetadataSchemas5Number(float64{/* values here */})
```

### 

```go
affiliateMetadataSchemas5 := shared.CreateAffiliateMetadataSchemas5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateMetadataSchemas5.Type {
	case shared.AffiliateMetadataSchemas5TypeAffiliateMetadataSchemas1:
		// affiliateMetadataSchemas5.AffiliateMetadataSchemas1 is populated
	case shared.AffiliateMetadataSchemas5TypeStr:
		// affiliateMetadataSchemas5.Str is populated
	case shared.AffiliateMetadataSchemas5TypeNumber:
		// affiliateMetadataSchemas5.Number is populated
	case shared.AffiliateMetadataSchemas5TypeBoolean:
		// affiliateMetadataSchemas5.Boolean is populated
}
```
