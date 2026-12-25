# AdsAdMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsAdMapped := shared.CreateAdsAdMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsAdMapped := shared.CreateAdsAdMappedStr(string{/* values here */})
```

### 

```go
adsAdMapped := shared.CreateAdsAdMappedNumber(float64{/* values here */})
```

### 

```go
adsAdMapped := shared.CreateAdsAdMappedBoolean(bool{/* values here */})
```

### 

```go
adsAdMapped := shared.CreateAdsAdMappedArrayOfAdsAd5([]shared.AdsAd5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAdMapped.Type {
	case shared.AdsAdMappedTypeMapOfAny:
		// adsAdMapped.MapOfAny is populated
	case shared.AdsAdMappedTypeStr:
		// adsAdMapped.Str is populated
	case shared.AdsAdMappedTypeNumber:
		// adsAdMapped.Number is populated
	case shared.AdsAdMappedTypeBoolean:
		// adsAdMapped.Boolean is populated
	case shared.AdsAdMappedTypeArrayOfAdsAd5:
		// adsAdMapped.ArrayOfAdsAd5 is populated
}
```
