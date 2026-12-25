# AdsCampaign5


## Supported Types

### AdsCampaign1

```go
adsCampaign5 := shared.CreateAdsCampaign5AdsCampaign1(shared.AdsCampaign1{/* values here */})
```

### 

```go
adsCampaign5 := shared.CreateAdsCampaign5Str(string{/* values here */})
```

### 

```go
adsCampaign5 := shared.CreateAdsCampaign5Number(float64{/* values here */})
```

### 

```go
adsCampaign5 := shared.CreateAdsCampaign5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch adsCampaign5.Type {
	case shared.AdsCampaign5TypeAdsCampaign1:
		// adsCampaign5.AdsCampaign1 is populated
	case shared.AdsCampaign5TypeStr:
		// adsCampaign5.Str is populated
	case shared.AdsCampaign5TypeNumber:
		// adsCampaign5.Number is populated
	case shared.AdsCampaign5TypeBoolean:
		// adsCampaign5.Boolean is populated
}
```
