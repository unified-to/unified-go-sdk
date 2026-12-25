# AdsAd5


## Supported Types

### AdsAd1

```go
adsAd5 := shared.CreateAdsAd5AdsAd1(shared.AdsAd1{/* values here */})
```

### 

```go
adsAd5 := shared.CreateAdsAd5Str(string{/* values here */})
```

### 

```go
adsAd5 := shared.CreateAdsAd5Number(float64{/* values here */})
```

### 

```go
adsAd5 := shared.CreateAdsAd5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAd5.Type {
	case shared.AdsAd5TypeAdsAd1:
		// adsAd5.AdsAd1 is populated
	case shared.AdsAd5TypeStr:
		// adsAd5.Str is populated
	case shared.AdsAd5TypeNumber:
		// adsAd5.Number is populated
	case shared.AdsAd5TypeBoolean:
		// adsAd5.Boolean is populated
}
```
