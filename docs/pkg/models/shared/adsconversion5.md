# AdsConversion5


## Supported Types

### AdsConversion1

```go
adsConversion5 := shared.CreateAdsConversion5AdsConversion1(shared.AdsConversion1{/* values here */})
```

### 

```go
adsConversion5 := shared.CreateAdsConversion5Str(string{/* values here */})
```

### 

```go
adsConversion5 := shared.CreateAdsConversion5Number(float64{/* values here */})
```

### 

```go
adsConversion5 := shared.CreateAdsConversion5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsConversion5.Type {
	case shared.AdsConversion5TypeAdsConversion1:
		// adsConversion5.AdsConversion1 is populated
	case shared.AdsConversion5TypeStr:
		// adsConversion5.Str is populated
	case shared.AdsConversion5TypeNumber:
		// adsConversion5.Number is populated
	case shared.AdsConversion5TypeBoolean:
		// adsConversion5.Boolean is populated
}
```
