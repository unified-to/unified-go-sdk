# AdsAudiencememberMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsAudiencememberMapped := shared.CreateAdsAudiencememberMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsAudiencememberMapped := shared.CreateAdsAudiencememberMappedStr(string{/* values here */})
```

### 

```go
adsAudiencememberMapped := shared.CreateAdsAudiencememberMappedNumber(float64{/* values here */})
```

### 

```go
adsAudiencememberMapped := shared.CreateAdsAudiencememberMappedBoolean(bool{/* values here */})
```

### 

```go
adsAudiencememberMapped := shared.CreateAdsAudiencememberMappedArrayOfAdsAudiencemember5([]shared.AdsAudiencemember5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAudiencememberMapped.Type {
	case shared.AdsAudiencememberMappedTypeMapOfAny:
		// adsAudiencememberMapped.MapOfAny is populated
	case shared.AdsAudiencememberMappedTypeStr:
		// adsAudiencememberMapped.Str is populated
	case shared.AdsAudiencememberMappedTypeNumber:
		// adsAudiencememberMapped.Number is populated
	case shared.AdsAudiencememberMappedTypeBoolean:
		// adsAudiencememberMapped.Boolean is populated
	case shared.AdsAudiencememberMappedTypeArrayOfAdsAudiencemember5:
		// adsAudiencememberMapped.ArrayOfAdsAudiencemember5 is populated
}
```
