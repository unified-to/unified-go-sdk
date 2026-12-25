# AffiliateConversionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
affiliateConversionMapped := shared.CreateAffiliateConversionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
affiliateConversionMapped := shared.CreateAffiliateConversionMappedStr(string{/* values here */})
```

### 

```go
affiliateConversionMapped := shared.CreateAffiliateConversionMappedNumber(float64{/* values here */})
```

### 

```go
affiliateConversionMapped := shared.CreateAffiliateConversionMappedBoolean(bool{/* values here */})
```

### 

```go
affiliateConversionMapped := shared.CreateAffiliateConversionMappedArrayOfAffiliateConversion5([]shared.AffiliateConversion5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateConversionMapped.Type {
	case shared.AffiliateConversionMappedTypeMapOfAny:
		// affiliateConversionMapped.MapOfAny is populated
	case shared.AffiliateConversionMappedTypeStr:
		// affiliateConversionMapped.Str is populated
	case shared.AffiliateConversionMappedTypeNumber:
		// affiliateConversionMapped.Number is populated
	case shared.AffiliateConversionMappedTypeBoolean:
		// affiliateConversionMapped.Boolean is populated
	case shared.AffiliateConversionMappedTypeArrayOfAffiliateConversion5:
		// affiliateConversionMapped.ArrayOfAffiliateConversion5 is populated
}
```
