# AdsConversionevent5


## Supported Types

### AdsConversionevent1

```go
adsConversionevent5 := shared.CreateAdsConversionevent5AdsConversionevent1(shared.AdsConversionevent1{/* values here */})
```

### 

```go
adsConversionevent5 := shared.CreateAdsConversionevent5Str(string{/* values here */})
```

### 

```go
adsConversionevent5 := shared.CreateAdsConversionevent5Number(float64{/* values here */})
```

### 

```go
adsConversionevent5 := shared.CreateAdsConversionevent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsConversionevent5.Type {
	case shared.AdsConversionevent5TypeAdsConversionevent1:
		// adsConversionevent5.AdsConversionevent1 is populated
	case shared.AdsConversionevent5TypeStr:
		// adsConversionevent5.Str is populated
	case shared.AdsConversionevent5TypeNumber:
		// adsConversionevent5.Number is populated
	case shared.AdsConversionevent5TypeBoolean:
		// adsConversionevent5.Boolean is populated
}
```
