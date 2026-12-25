# AdsInventory5


## Supported Types

### AdsInventory1

```go
adsInventory5 := shared.CreateAdsInventory5AdsInventory1(shared.AdsInventory1{/* values here */})
```

### 

```go
adsInventory5 := shared.CreateAdsInventory5Str(string{/* values here */})
```

### 

```go
adsInventory5 := shared.CreateAdsInventory5Number(float64{/* values here */})
```

### 

```go
adsInventory5 := shared.CreateAdsInventory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsInventory5.Type {
	case shared.AdsInventory5TypeAdsInventory1:
		// adsInventory5.AdsInventory1 is populated
	case shared.AdsInventory5TypeStr:
		// adsInventory5.Str is populated
	case shared.AdsInventory5TypeNumber:
		// adsInventory5.Number is populated
	case shared.AdsInventory5TypeBoolean:
		// adsInventory5.Boolean is populated
}
```
