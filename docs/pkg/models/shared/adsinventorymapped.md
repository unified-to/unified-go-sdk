# AdsInventoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
adsInventoryMapped := shared.CreateAdsInventoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
adsInventoryMapped := shared.CreateAdsInventoryMappedStr(string{/* values here */})
```

### 

```go
adsInventoryMapped := shared.CreateAdsInventoryMappedNumber(float64{/* values here */})
```

### 

```go
adsInventoryMapped := shared.CreateAdsInventoryMappedBoolean(bool{/* values here */})
```

### 

```go
adsInventoryMapped := shared.CreateAdsInventoryMappedArrayOfAdsInventory5([]shared.AdsInventory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsInventoryMapped.Type {
	case shared.AdsInventoryMappedTypeMapOfAny:
		// adsInventoryMapped.MapOfAny is populated
	case shared.AdsInventoryMappedTypeStr:
		// adsInventoryMapped.Str is populated
	case shared.AdsInventoryMappedTypeNumber:
		// adsInventoryMapped.Number is populated
	case shared.AdsInventoryMappedTypeBoolean:
		// adsInventoryMapped.Boolean is populated
	case shared.AdsInventoryMappedTypeArrayOfAdsInventory5:
		// adsInventoryMapped.ArrayOfAdsInventory5 is populated
}
```
