# AdsKeyword5


## Supported Types

### AdsKeyword1

```go
adsKeyword5 := shared.CreateAdsKeyword5AdsKeyword1(shared.AdsKeyword1{/* values here */})
```

### 

```go
adsKeyword5 := shared.CreateAdsKeyword5Str(string{/* values here */})
```

### 

```go
adsKeyword5 := shared.CreateAdsKeyword5Number(float64{/* values here */})
```

### 

```go
adsKeyword5 := shared.CreateAdsKeyword5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsKeyword5.Type {
	case shared.AdsKeyword5TypeAdsKeyword1:
		// adsKeyword5.AdsKeyword1 is populated
	case shared.AdsKeyword5TypeStr:
		// adsKeyword5.Str is populated
	case shared.AdsKeyword5TypeNumber:
		// adsKeyword5.Number is populated
	case shared.AdsKeyword5TypeBoolean:
		// adsKeyword5.Boolean is populated
}
```
