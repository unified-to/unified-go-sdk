# AdsKeywordPatchMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsKeywordPatchMapped := shared.CreateAdsKeywordPatchMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsKeywordPatchMapped := shared.CreateAdsKeywordPatchMappedStr(string{/* values here */})
```

### 

```go
adsKeywordPatchMapped := shared.CreateAdsKeywordPatchMappedNumber(float64{/* values here */})
```

### 

```go
adsKeywordPatchMapped := shared.CreateAdsKeywordPatchMappedBoolean(bool{/* values here */})
```

### 

```go
adsKeywordPatchMapped := shared.CreateAdsKeywordPatchMappedArrayOfAdsKeywordPatch5([]shared.AdsKeywordPatch5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsKeywordPatchMapped.Type {
	case shared.AdsKeywordPatchMappedTypeMapOfAny:
		// adsKeywordPatchMapped.MapOfAny is populated
	case shared.AdsKeywordPatchMappedTypeStr:
		// adsKeywordPatchMapped.Str is populated
	case shared.AdsKeywordPatchMappedTypeNumber:
		// adsKeywordPatchMapped.Number is populated
	case shared.AdsKeywordPatchMappedTypeBoolean:
		// adsKeywordPatchMapped.Boolean is populated
	case shared.AdsKeywordPatchMappedTypeArrayOfAdsKeywordPatch5:
		// adsKeywordPatchMapped.ArrayOfAdsKeywordPatch5 is populated
}
```
