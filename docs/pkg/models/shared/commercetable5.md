# CommerceTable5


## Supported Types

### CommerceTable1

```go
commerceTable5 := shared.CreateCommerceTable5CommerceTable1(shared.CommerceTable1{/* values here */})
```

### 

```go
commerceTable5 := shared.CreateCommerceTable5Str(string{/* values here */})
```

### 

```go
commerceTable5 := shared.CreateCommerceTable5Number(float64{/* values here */})
```

### 

```go
commerceTable5 := shared.CreateCommerceTable5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceTable5.Type {
	case shared.CommerceTable5TypeCommerceTable1:
		// commerceTable5.CommerceTable1 is populated
	case shared.CommerceTable5TypeStr:
		// commerceTable5.Str is populated
	case shared.CommerceTable5TypeNumber:
		// commerceTable5.Number is populated
	case shared.CommerceTable5TypeBoolean:
		// commerceTable5.Boolean is populated
}
```
