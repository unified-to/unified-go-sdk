# AdsReport5


## Supported Types

### AdsReport1

```go
adsReport5 := shared.CreateAdsReport5AdsReport1(shared.AdsReport1{/* values here */})
```

### 

```go
adsReport5 := shared.CreateAdsReport5Str(string{/* values here */})
```

### 

```go
adsReport5 := shared.CreateAdsReport5Number(float64{/* values here */})
```

### 

```go
adsReport5 := shared.CreateAdsReport5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsReport5.Type {
	case shared.AdsReport5TypeAdsReport1:
		// adsReport5.AdsReport1 is populated
	case shared.AdsReport5TypeStr:
		// adsReport5.Str is populated
	case shared.AdsReport5TypeNumber:
		// adsReport5.Number is populated
	case shared.AdsReport5TypeBoolean:
		// adsReport5.Boolean is populated
}
```
