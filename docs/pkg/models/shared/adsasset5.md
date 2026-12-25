# AdsAsset5


## Supported Types

### AdsAsset1

```go
adsAsset5 := shared.CreateAdsAsset5AdsAsset1(shared.AdsAsset1{/* values here */})
```

### 

```go
adsAsset5 := shared.CreateAdsAsset5Str(string{/* values here */})
```

### 

```go
adsAsset5 := shared.CreateAdsAsset5Number(float64{/* values here */})
```

### 

```go
adsAsset5 := shared.CreateAdsAsset5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAsset5.Type {
	case shared.AdsAsset5TypeAdsAsset1:
		// adsAsset5.AdsAsset1 is populated
	case shared.AdsAsset5TypeStr:
		// adsAsset5.Str is populated
	case shared.AdsAsset5TypeNumber:
		// adsAsset5.Number is populated
	case shared.AdsAsset5TypeBoolean:
		// adsAsset5.Boolean is populated
}
```
