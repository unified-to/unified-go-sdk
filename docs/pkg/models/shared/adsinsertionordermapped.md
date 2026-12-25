# AdsInsertionorderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsInsertionorderMapped := shared.CreateAdsInsertionorderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsInsertionorderMapped := shared.CreateAdsInsertionorderMappedStr(string{/* values here */})
```

### 

```go
adsInsertionorderMapped := shared.CreateAdsInsertionorderMappedNumber(float64{/* values here */})
```

### 

```go
adsInsertionorderMapped := shared.CreateAdsInsertionorderMappedBoolean(bool{/* values here */})
```

### 

```go
adsInsertionorderMapped := shared.CreateAdsInsertionorderMappedArrayOfAdsInsertionorder5([]shared.AdsInsertionorder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsInsertionorderMapped.Type {
	case shared.AdsInsertionorderMappedTypeMapOfAny:
		// adsInsertionorderMapped.MapOfAny is populated
	case shared.AdsInsertionorderMappedTypeStr:
		// adsInsertionorderMapped.Str is populated
	case shared.AdsInsertionorderMappedTypeNumber:
		// adsInsertionorderMapped.Number is populated
	case shared.AdsInsertionorderMappedTypeBoolean:
		// adsInsertionorderMapped.Boolean is populated
	case shared.AdsInsertionorderMappedTypeArrayOfAdsInsertionorder5:
		// adsInsertionorderMapped.ArrayOfAdsInsertionorder5 is populated
}
```
