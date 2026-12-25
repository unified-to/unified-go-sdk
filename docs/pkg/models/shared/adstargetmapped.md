# AdsTargetMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsTargetMapped := shared.CreateAdsTargetMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsTargetMapped := shared.CreateAdsTargetMappedStr(string{/* values here */})
```

### 

```go
adsTargetMapped := shared.CreateAdsTargetMappedNumber(float64{/* values here */})
```

### 

```go
adsTargetMapped := shared.CreateAdsTargetMappedBoolean(bool{/* values here */})
```

### 

```go
adsTargetMapped := shared.CreateAdsTargetMappedArrayOfAdsTarget5([]shared.AdsTarget5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsTargetMapped.Type {
	case shared.AdsTargetMappedTypeMapOfAny:
		// adsTargetMapped.MapOfAny is populated
	case shared.AdsTargetMappedTypeStr:
		// adsTargetMapped.Str is populated
	case shared.AdsTargetMappedTypeNumber:
		// adsTargetMapped.Number is populated
	case shared.AdsTargetMappedTypeBoolean:
		// adsTargetMapped.Boolean is populated
	case shared.AdsTargetMappedTypeArrayOfAdsTarget5:
		// adsTargetMapped.ArrayOfAdsTarget5 is populated
}
```
