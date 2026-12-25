# AdsAudienceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsAudienceMapped := shared.CreateAdsAudienceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsAudienceMapped := shared.CreateAdsAudienceMappedStr(string{/* values here */})
```

### 

```go
adsAudienceMapped := shared.CreateAdsAudienceMappedNumber(float64{/* values here */})
```

### 

```go
adsAudienceMapped := shared.CreateAdsAudienceMappedBoolean(bool{/* values here */})
```

### 

```go
adsAudienceMapped := shared.CreateAdsAudienceMappedArrayOfAdsAudience5([]shared.AdsAudience5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAudienceMapped.Type {
	case shared.AdsAudienceMappedTypeMapOfAny:
		// adsAudienceMapped.MapOfAny is populated
	case shared.AdsAudienceMappedTypeStr:
		// adsAudienceMapped.Str is populated
	case shared.AdsAudienceMappedTypeNumber:
		// adsAudienceMapped.Number is populated
	case shared.AdsAudienceMappedTypeBoolean:
		// adsAudienceMapped.Boolean is populated
	case shared.AdsAudienceMappedTypeArrayOfAdsAudience5:
		// adsAudienceMapped.ArrayOfAdsAudience5 is populated
}
```
