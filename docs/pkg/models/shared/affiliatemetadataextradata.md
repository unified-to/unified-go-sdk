# AffiliateMetadataExtraData


## Supported Types

### 

```go
affiliateMetadataExtraData := shared.CreateAffiliateMetadataExtraDataMapOfAny(map[string]any{/* values here */})
```

### 

```go
affiliateMetadataExtraData := shared.CreateAffiliateMetadataExtraDataStr(string{/* values here */})
```

### 

```go
affiliateMetadataExtraData := shared.CreateAffiliateMetadataExtraDataNumber(float64{/* values here */})
```

### 

```go
affiliateMetadataExtraData := shared.CreateAffiliateMetadataExtraDataBoolean(bool{/* values here */})
```

### 

```go
affiliateMetadataExtraData := shared.CreateAffiliateMetadataExtraDataArrayOfAffiliateMetadata5([]shared.AffiliateMetadata5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateMetadataExtraData.Type {
	case shared.AffiliateMetadataExtraDataTypeMapOfAny:
		// affiliateMetadataExtraData.MapOfAny is populated
	case shared.AffiliateMetadataExtraDataTypeStr:
		// affiliateMetadataExtraData.Str is populated
	case shared.AffiliateMetadataExtraDataTypeNumber:
		// affiliateMetadataExtraData.Number is populated
	case shared.AffiliateMetadataExtraDataTypeBoolean:
		// affiliateMetadataExtraData.Boolean is populated
	case shared.AffiliateMetadataExtraDataTypeArrayOfAffiliateMetadata5:
		// affiliateMetadataExtraData.ArrayOfAffiliateMetadata5 is populated
}
```
