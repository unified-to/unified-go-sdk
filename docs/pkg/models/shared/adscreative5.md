# AdsCreative5


## Supported Types

### AdsCreative1

```go
adsCreative5 := shared.CreateAdsCreative5AdsCreative1(shared.AdsCreative1{/* values here */})
```

### 

```go
adsCreative5 := shared.CreateAdsCreative5Str(string{/* values here */})
```

### 

```go
adsCreative5 := shared.CreateAdsCreative5Number(float64{/* values here */})
```

### 

```go
adsCreative5 := shared.CreateAdsCreative5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsCreative5.Type {
	case shared.AdsCreative5TypeAdsCreative1:
		// adsCreative5.AdsCreative1 is populated
	case shared.AdsCreative5TypeStr:
		// adsCreative5.Str is populated
	case shared.AdsCreative5TypeNumber:
		// adsCreative5.Number is populated
	case shared.AdsCreative5TypeBoolean:
		// adsCreative5.Boolean is populated
}
```
