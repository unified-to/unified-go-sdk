# AdsReportMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsReportMapped := shared.CreateAdsReportMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsReportMapped := shared.CreateAdsReportMappedStr(string{/* values here */})
```

### 

```go
adsReportMapped := shared.CreateAdsReportMappedNumber(float64{/* values here */})
```

### 

```go
adsReportMapped := shared.CreateAdsReportMappedBoolean(bool{/* values here */})
```

### 

```go
adsReportMapped := shared.CreateAdsReportMappedArrayOfAdsReport5([]shared.AdsReport5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsReportMapped.Type {
	case shared.AdsReportMappedTypeMapOfAny:
		// adsReportMapped.MapOfAny is populated
	case shared.AdsReportMappedTypeStr:
		// adsReportMapped.Str is populated
	case shared.AdsReportMappedTypeNumber:
		// adsReportMapped.Number is populated
	case shared.AdsReportMappedTypeBoolean:
		// adsReportMapped.Boolean is populated
	case shared.AdsReportMappedTypeArrayOfAdsReport5:
		// adsReportMapped.ArrayOfAdsReport5 is populated
}
```
