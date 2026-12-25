# AdsKeywordPatch5


## Supported Types

### AdsKeywordPatch1

```go
adsKeywordPatch5 := shared.CreateAdsKeywordPatch5AdsKeywordPatch1(shared.AdsKeywordPatch1{/* values here */})
```

### 

```go
adsKeywordPatch5 := shared.CreateAdsKeywordPatch5Str(string{/* values here */})
```

### 

```go
adsKeywordPatch5 := shared.CreateAdsKeywordPatch5Number(float64{/* values here */})
```

### 

```go
adsKeywordPatch5 := shared.CreateAdsKeywordPatch5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsKeywordPatch5.Type {
	case shared.AdsKeywordPatch5TypeAdsKeywordPatch1:
		// adsKeywordPatch5.AdsKeywordPatch1 is populated
	case shared.AdsKeywordPatch5TypeStr:
		// adsKeywordPatch5.Str is populated
	case shared.AdsKeywordPatch5TypeNumber:
		// adsKeywordPatch5.Number is populated
	case shared.AdsKeywordPatch5TypeBoolean:
		// adsKeywordPatch5.Boolean is populated
}
```
