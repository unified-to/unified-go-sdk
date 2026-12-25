# AdsAudiencemember5


## Supported Types

### AdsAudiencemember1

```go
adsAudiencemember5 := shared.CreateAdsAudiencemember5AdsAudiencemember1(shared.AdsAudiencemember1{/* values here */})
```

### 

```go
adsAudiencemember5 := shared.CreateAdsAudiencemember5Str(string{/* values here */})
```

### 

```go
adsAudiencemember5 := shared.CreateAdsAudiencemember5Number(float64{/* values here */})
```

### 

```go
adsAudiencemember5 := shared.CreateAdsAudiencemember5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsAudiencemember5.Type {
	case shared.AdsAudiencemember5TypeAdsAudiencemember1:
		// adsAudiencemember5.AdsAudiencemember1 is populated
	case shared.AdsAudiencemember5TypeStr:
		// adsAudiencemember5.Str is populated
	case shared.AdsAudiencemember5TypeNumber:
		// adsAudiencemember5.Number is populated
	case shared.AdsAudiencemember5TypeBoolean:
		// adsAudiencemember5.Boolean is populated
}
```
