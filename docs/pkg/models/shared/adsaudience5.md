# AdsAudience5


## Supported Types

### AdsAudience1

```go
adsAudience5 := shared.CreateAdsAudience5AdsAudience1(shared.AdsAudience1{/* values here */})
```

### 

```go
adsAudience5 := shared.CreateAdsAudience5Str(string{/* values here */})
```

### 

```go
adsAudience5 := shared.CreateAdsAudience5Number(float64{/* values here */})
```

### 

```go
adsAudience5 := shared.CreateAdsAudience5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAudience5.Type {
	case shared.AdsAudience5TypeAdsAudience1:
		// adsAudience5.AdsAudience1 is populated
	case shared.AdsAudience5TypeStr:
		// adsAudience5.Str is populated
	case shared.AdsAudience5TypeNumber:
		// adsAudience5.Number is populated
	case shared.AdsAudience5TypeBoolean:
		// adsAudience5.Boolean is populated
}
```
