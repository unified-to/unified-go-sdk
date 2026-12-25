# AdsConversionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsConversionMapped := shared.CreateAdsConversionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsConversionMapped := shared.CreateAdsConversionMappedStr(string{/* values here */})
```

### 

```go
adsConversionMapped := shared.CreateAdsConversionMappedNumber(float64{/* values here */})
```

### 

```go
adsConversionMapped := shared.CreateAdsConversionMappedBoolean(bool{/* values here */})
```

### 

```go
adsConversionMapped := shared.CreateAdsConversionMappedArrayOfAdsConversion5([]shared.AdsConversion5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsConversionMapped.Type {
	case shared.AdsConversionMappedTypeMapOfAny:
		// adsConversionMapped.MapOfAny is populated
	case shared.AdsConversionMappedTypeStr:
		// adsConversionMapped.Str is populated
	case shared.AdsConversionMappedTypeNumber:
		// adsConversionMapped.Number is populated
	case shared.AdsConversionMappedTypeBoolean:
		// adsConversionMapped.Boolean is populated
	case shared.AdsConversionMappedTypeArrayOfAdsConversion5:
		// adsConversionMapped.ArrayOfAdsConversion5 is populated
}
```
