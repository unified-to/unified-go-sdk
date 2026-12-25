# AdsOrganization5


## Supported Types

### AdsOrganization1

```go
adsOrganization5 := shared.CreateAdsOrganization5AdsOrganization1(shared.AdsOrganization1{/* values here */})
```

### 

```go
adsOrganization5 := shared.CreateAdsOrganization5Str(string{/* values here */})
```

### 

```go
adsOrganization5 := shared.CreateAdsOrganization5Number(float64{/* values here */})
```

### 

```go
adsOrganization5 := shared.CreateAdsOrganization5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsOrganization5.Type {
	case shared.AdsOrganization5TypeAdsOrganization1:
		// adsOrganization5.AdsOrganization1 is populated
	case shared.AdsOrganization5TypeStr:
		// adsOrganization5.Str is populated
	case shared.AdsOrganization5TypeNumber:
		// adsOrganization5.Number is populated
	case shared.AdsOrganization5TypeBoolean:
		// adsOrganization5.Boolean is populated
}
```
