# AdsGroup5


## Supported Types

### AdsGroup1

```go
adsGroup5 := shared.CreateAdsGroup5AdsGroup1(shared.AdsGroup1{/* values here */})
```

### 

```go
adsGroup5 := shared.CreateAdsGroup5Str(string{/* values here */})
```

### 

```go
adsGroup5 := shared.CreateAdsGroup5Number(float64{/* values here */})
```

### 

```go
adsGroup5 := shared.CreateAdsGroup5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsGroup5.Type {
	case shared.AdsGroup5TypeAdsGroup1:
		// adsGroup5.AdsGroup1 is populated
	case shared.AdsGroup5TypeStr:
		// adsGroup5.Str is populated
	case shared.AdsGroup5TypeNumber:
		// adsGroup5.Number is populated
	case shared.AdsGroup5TypeBoolean:
		// adsGroup5.Boolean is populated
}
```
