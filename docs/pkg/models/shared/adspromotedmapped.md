# AdsPromotedMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsPromotedMapped := shared.CreateAdsPromotedMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsPromotedMapped := shared.CreateAdsPromotedMappedStr(string{/* values here */})
```

### 

```go
adsPromotedMapped := shared.CreateAdsPromotedMappedNumber(float64{/* values here */})
```

### 

```go
adsPromotedMapped := shared.CreateAdsPromotedMappedBoolean(bool{/* values here */})
```

### 

```go
adsPromotedMapped := shared.CreateAdsPromotedMappedArrayOfAdsPromoted5([]shared.AdsPromoted5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsPromotedMapped.Type {
	case shared.AdsPromotedMappedTypeMapOfAny:
		// adsPromotedMapped.MapOfAny is populated
	case shared.AdsPromotedMappedTypeStr:
		// adsPromotedMapped.Str is populated
	case shared.AdsPromotedMappedTypeNumber:
		// adsPromotedMapped.Number is populated
	case shared.AdsPromotedMappedTypeBoolean:
		// adsPromotedMapped.Boolean is populated
	case shared.AdsPromotedMappedTypeArrayOfAdsPromoted5:
		// adsPromotedMapped.ArrayOfAdsPromoted5 is populated
}
```
