# AdsAssetMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsAssetMapped := shared.CreateAdsAssetMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsAssetMapped := shared.CreateAdsAssetMappedStr(string{/* values here */})
```

### 

```go
adsAssetMapped := shared.CreateAdsAssetMappedNumber(float64{/* values here */})
```

### 

```go
adsAssetMapped := shared.CreateAdsAssetMappedBoolean(bool{/* values here */})
```

### 

```go
adsAssetMapped := shared.CreateAdsAssetMappedArrayOfAdsAsset5([]shared.AdsAsset5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAssetMapped.Type {
	case shared.AdsAssetMappedTypeMapOfAny:
		// adsAssetMapped.MapOfAny is populated
	case shared.AdsAssetMappedTypeStr:
		// adsAssetMapped.Str is populated
	case shared.AdsAssetMappedTypeNumber:
		// adsAssetMapped.Number is populated
	case shared.AdsAssetMappedTypeBoolean:
		// adsAssetMapped.Boolean is populated
	case shared.AdsAssetMappedTypeArrayOfAdsAsset5:
		// adsAssetMapped.ArrayOfAdsAsset5 is populated
}
```
