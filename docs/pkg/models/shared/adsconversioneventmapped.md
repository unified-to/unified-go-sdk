# AdsConversioneventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsConversioneventMapped := shared.CreateAdsConversioneventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsConversioneventMapped := shared.CreateAdsConversioneventMappedStr(string{/* values here */})
```

### 

```go
adsConversioneventMapped := shared.CreateAdsConversioneventMappedNumber(float64{/* values here */})
```

### 

```go
adsConversioneventMapped := shared.CreateAdsConversioneventMappedBoolean(bool{/* values here */})
```

### 

```go
adsConversioneventMapped := shared.CreateAdsConversioneventMappedArrayOfAdsConversionevent5([]shared.AdsConversionevent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsConversioneventMapped.Type {
	case shared.AdsConversioneventMappedTypeMapOfAny:
		// adsConversioneventMapped.MapOfAny is populated
	case shared.AdsConversioneventMappedTypeStr:
		// adsConversioneventMapped.Str is populated
	case shared.AdsConversioneventMappedTypeNumber:
		// adsConversioneventMapped.Number is populated
	case shared.AdsConversioneventMappedTypeBoolean:
		// adsConversioneventMapped.Boolean is populated
	case shared.AdsConversioneventMappedTypeArrayOfAdsConversionevent5:
		// adsConversioneventMapped.ArrayOfAdsConversionevent5 is populated
}
```
