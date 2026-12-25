# AdsGroupMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsGroupMapped := shared.CreateAdsGroupMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsGroupMapped := shared.CreateAdsGroupMappedStr(string{/* values here */})
```

### 

```go
adsGroupMapped := shared.CreateAdsGroupMappedNumber(float64{/* values here */})
```

### 

```go
adsGroupMapped := shared.CreateAdsGroupMappedBoolean(bool{/* values here */})
```

### 

```go
adsGroupMapped := shared.CreateAdsGroupMappedArrayOfAdsGroup5([]shared.AdsGroup5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsGroupMapped.Type {
	case shared.AdsGroupMappedTypeMapOfAny:
		// adsGroupMapped.MapOfAny is populated
	case shared.AdsGroupMappedTypeStr:
		// adsGroupMapped.Str is populated
	case shared.AdsGroupMappedTypeNumber:
		// adsGroupMapped.Number is populated
	case shared.AdsGroupMappedTypeBoolean:
		// adsGroupMapped.Boolean is populated
	case shared.AdsGroupMappedTypeArrayOfAdsGroup5:
		// adsGroupMapped.ArrayOfAdsGroup5 is populated
}
```
