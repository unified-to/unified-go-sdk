# CommerceItem5


## Supported Types

### CommerceItem1

```go
commerceItem5 := shared.CreateCommerceItem5CommerceItem1(shared.CommerceItem1{/* values here */})
```

### 

```go
commerceItem5 := shared.CreateCommerceItem5Str(string{/* values here */})
```

### 

```go
commerceItem5 := shared.CreateCommerceItem5Number(float64{/* values here */})
```

### 

```go
commerceItem5 := shared.CreateCommerceItem5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceItem5.Type {
	case shared.CommerceItem5TypeCommerceItem1:
		// commerceItem5.CommerceItem1 is populated
	case shared.CommerceItem5TypeStr:
		// commerceItem5.Str is populated
	case shared.CommerceItem5TypeNumber:
		// commerceItem5.Number is populated
	case shared.CommerceItem5TypeBoolean:
		// commerceItem5.Boolean is populated
}
```
