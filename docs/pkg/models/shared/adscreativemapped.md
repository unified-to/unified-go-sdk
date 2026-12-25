# AdsCreativeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsCreativeMapped := shared.CreateAdsCreativeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsCreativeMapped := shared.CreateAdsCreativeMappedStr(string{/* values here */})
```

### 

```go
adsCreativeMapped := shared.CreateAdsCreativeMappedNumber(float64{/* values here */})
```

### 

```go
adsCreativeMapped := shared.CreateAdsCreativeMappedBoolean(bool{/* values here */})
```

### 

```go
adsCreativeMapped := shared.CreateAdsCreativeMappedArrayOfAdsCreative5([]shared.AdsCreative5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsCreativeMapped.Type {
	case shared.AdsCreativeMappedTypeMapOfAny:
		// adsCreativeMapped.MapOfAny is populated
	case shared.AdsCreativeMappedTypeStr:
		// adsCreativeMapped.Str is populated
	case shared.AdsCreativeMappedTypeNumber:
		// adsCreativeMapped.Number is populated
	case shared.AdsCreativeMappedTypeBoolean:
		// adsCreativeMapped.Boolean is populated
	case shared.AdsCreativeMappedTypeArrayOfAdsCreative5:
		// adsCreativeMapped.ArrayOfAdsCreative5 is populated
}
```
