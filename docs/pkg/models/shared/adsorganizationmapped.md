# AdsOrganizationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsOrganizationMapped := shared.CreateAdsOrganizationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsOrganizationMapped := shared.CreateAdsOrganizationMappedStr(string{/* values here */})
```

### 

```go
adsOrganizationMapped := shared.CreateAdsOrganizationMappedNumber(float64{/* values here */})
```

### 

```go
adsOrganizationMapped := shared.CreateAdsOrganizationMappedBoolean(bool{/* values here */})
```

### 

```go
adsOrganizationMapped := shared.CreateAdsOrganizationMappedArrayOfAdsOrganization5([]shared.AdsOrganization5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsOrganizationMapped.Type {
	case shared.AdsOrganizationMappedTypeMapOfAny:
		// adsOrganizationMapped.MapOfAny is populated
	case shared.AdsOrganizationMappedTypeStr:
		// adsOrganizationMapped.Str is populated
	case shared.AdsOrganizationMappedTypeNumber:
		// adsOrganizationMapped.Number is populated
	case shared.AdsOrganizationMappedTypeBoolean:
		// adsOrganizationMapped.Boolean is populated
	case shared.AdsOrganizationMappedTypeArrayOfAdsOrganization5:
		// adsOrganizationMapped.ArrayOfAdsOrganization5 is populated
}
```
