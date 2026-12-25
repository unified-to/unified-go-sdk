# AdsInsertionorder5


## Supported Types

### AdsInsertionorder1

```go
adsInsertionorder5 := shared.CreateAdsInsertionorder5AdsInsertionorder1(shared.AdsInsertionorder1{/* values here */})
```

### 

```go
adsInsertionorder5 := shared.CreateAdsInsertionorder5Str(string{/* values here */})
```

### 

```go
adsInsertionorder5 := shared.CreateAdsInsertionorder5Number(float64{/* values here */})
```

### 

```go
adsInsertionorder5 := shared.CreateAdsInsertionorder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsInsertionorder5.Type {
	case shared.AdsInsertionorder5TypeAdsInsertionorder1:
		// adsInsertionorder5.AdsInsertionorder1 is populated
	case shared.AdsInsertionorder5TypeStr:
		// adsInsertionorder5.Str is populated
	case shared.AdsInsertionorder5TypeNumber:
		// adsInsertionorder5.Number is populated
	case shared.AdsInsertionorder5TypeBoolean:
		// adsInsertionorder5.Boolean is populated
}
```
