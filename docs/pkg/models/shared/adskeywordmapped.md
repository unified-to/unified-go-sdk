# AdsKeywordMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsKeywordMapped := shared.CreateAdsKeywordMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsKeywordMapped := shared.CreateAdsKeywordMappedStr(string{/* values here */})
```

### 

```go
adsKeywordMapped := shared.CreateAdsKeywordMappedNumber(float64{/* values here */})
```

### 

```go
adsKeywordMapped := shared.CreateAdsKeywordMappedBoolean(bool{/* values here */})
```

### 

```go
adsKeywordMapped := shared.CreateAdsKeywordMappedArrayOfAdsKeyword5([]shared.AdsKeyword5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsKeywordMapped.Type {
	case shared.AdsKeywordMappedTypeMapOfAny:
		// adsKeywordMapped.MapOfAny is populated
	case shared.AdsKeywordMappedTypeStr:
		// adsKeywordMapped.Str is populated
	case shared.AdsKeywordMappedTypeNumber:
		// adsKeywordMapped.Number is populated
	case shared.AdsKeywordMappedTypeBoolean:
		// adsKeywordMapped.Boolean is populated
	case shared.AdsKeywordMappedTypeArrayOfAdsKeyword5:
		// adsKeywordMapped.ArrayOfAdsKeyword5 is populated
}
```
