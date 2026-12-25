# AffiliateReportMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
affiliateReportMapped := shared.CreateAffiliateReportMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
affiliateReportMapped := shared.CreateAffiliateReportMappedStr(string{/* values here */})
```

### 

```go
affiliateReportMapped := shared.CreateAffiliateReportMappedNumber(float64{/* values here */})
```

### 

```go
affiliateReportMapped := shared.CreateAffiliateReportMappedBoolean(bool{/* values here */})
```

### 

```go
affiliateReportMapped := shared.CreateAffiliateReportMappedArrayOfAffiliateReport5([]shared.AffiliateReport5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateReportMapped.Type {
	case shared.AffiliateReportMappedTypeMapOfAny:
		// affiliateReportMapped.MapOfAny is populated
	case shared.AffiliateReportMappedTypeStr:
		// affiliateReportMapped.Str is populated
	case shared.AffiliateReportMappedTypeNumber:
		// affiliateReportMapped.Number is populated
	case shared.AffiliateReportMappedTypeBoolean:
		// affiliateReportMapped.Boolean is populated
	case shared.AffiliateReportMappedTypeArrayOfAffiliateReport5:
		// affiliateReportMapped.ArrayOfAffiliateReport5 is populated
}
```
