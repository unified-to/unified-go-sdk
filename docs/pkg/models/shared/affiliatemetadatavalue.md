# AffiliateMetadataValue

The field's value, typed by `format`.


## Supported Types

### 

```go
affiliateMetadataValue := shared.CreateAffiliateMetadataValueMapOfAny(map[string]any{/* values here */})
```

### 

```go
affiliateMetadataValue := shared.CreateAffiliateMetadataValueStr(string{/* values here */})
```

### 

```go
affiliateMetadataValue := shared.CreateAffiliateMetadataValueNumber(float64{/* values here */})
```

### 

```go
affiliateMetadataValue := shared.CreateAffiliateMetadataValueBoolean(bool{/* values here */})
```

### 

```go
affiliateMetadataValue := shared.CreateAffiliateMetadataValueArrayOfAffiliateMetadataSchemas5([]shared.AffiliateMetadataSchemas5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateMetadataValue.Type {
	case shared.AffiliateMetadataValueTypeMapOfAny:
		// affiliateMetadataValue.MapOfAny is populated
	case shared.AffiliateMetadataValueTypeStr:
		// affiliateMetadataValue.Str is populated
	case shared.AffiliateMetadataValueTypeNumber:
		// affiliateMetadataValue.Number is populated
	case shared.AffiliateMetadataValueTypeBoolean:
		// affiliateMetadataValue.Boolean is populated
	case shared.AffiliateMetadataValueTypeArrayOfAffiliateMetadataSchemas5:
		// affiliateMetadataValue.ArrayOfAffiliateMetadataSchemas5 is populated
}
```
