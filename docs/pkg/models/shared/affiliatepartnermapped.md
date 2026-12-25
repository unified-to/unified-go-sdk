# AffiliatePartnerMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
affiliatePartnerMapped := shared.CreateAffiliatePartnerMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
affiliatePartnerMapped := shared.CreateAffiliatePartnerMappedStr(string{/* values here */})
```

### 

```go
affiliatePartnerMapped := shared.CreateAffiliatePartnerMappedNumber(float64{/* values here */})
```

### 

```go
affiliatePartnerMapped := shared.CreateAffiliatePartnerMappedBoolean(bool{/* values here */})
```

### 

```go
affiliatePartnerMapped := shared.CreateAffiliatePartnerMappedArrayOfAffiliatePartner5([]shared.AffiliatePartner5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliatePartnerMapped.Type {
	case shared.AffiliatePartnerMappedTypeMapOfAny:
		// affiliatePartnerMapped.MapOfAny is populated
	case shared.AffiliatePartnerMappedTypeStr:
		// affiliatePartnerMapped.Str is populated
	case shared.AffiliatePartnerMappedTypeNumber:
		// affiliatePartnerMapped.Number is populated
	case shared.AffiliatePartnerMappedTypeBoolean:
		// affiliatePartnerMapped.Boolean is populated
	case shared.AffiliatePartnerMappedTypeArrayOfAffiliatePartner5:
		// affiliatePartnerMapped.ArrayOfAffiliatePartner5 is populated
}
```
