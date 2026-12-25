# AdsTarget5


## Supported Types

### AdsTarget1

```go
adsTarget5 := shared.CreateAdsTarget5AdsTarget1(shared.AdsTarget1{/* values here */})
```

### 

```go
adsTarget5 := shared.CreateAdsTarget5Str(string{/* values here */})
```

### 

```go
adsTarget5 := shared.CreateAdsTarget5Number(float64{/* values here */})
```

### 

```go
adsTarget5 := shared.CreateAdsTarget5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsTarget5.Type {
	case shared.AdsTarget5TypeAdsTarget1:
		// adsTarget5.AdsTarget1 is populated
	case shared.AdsTarget5TypeStr:
		// adsTarget5.Str is populated
	case shared.AdsTarget5TypeNumber:
		// adsTarget5.Number is populated
	case shared.AdsTarget5TypeBoolean:
		// adsTarget5.Boolean is populated
}
```
