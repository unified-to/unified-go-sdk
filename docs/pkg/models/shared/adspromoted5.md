# AdsPromoted5


## Supported Types

### AdsPromoted1

```go
adsPromoted5 := shared.CreateAdsPromoted5AdsPromoted1(shared.AdsPromoted1{/* values here */})
```

### 

```go
adsPromoted5 := shared.CreateAdsPromoted5Str(string{/* values here */})
```

### 

```go
adsPromoted5 := shared.CreateAdsPromoted5Number(float64{/* values here */})
```

### 

```go
adsPromoted5 := shared.CreateAdsPromoted5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsPromoted5.Type {
	case shared.AdsPromoted5TypeAdsPromoted1:
		// adsPromoted5.AdsPromoted1 is populated
	case shared.AdsPromoted5TypeStr:
		// adsPromoted5.Str is populated
	case shared.AdsPromoted5TypeNumber:
		// adsPromoted5.Number is populated
	case shared.AdsPromoted5TypeBoolean:
		// adsPromoted5.Boolean is populated
}
```
