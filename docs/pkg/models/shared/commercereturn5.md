# CommerceReturn5


## Supported Types

### CommerceReturn1

```go
commerceReturn5 := shared.CreateCommerceReturn5CommerceReturn1(shared.CommerceReturn1{/* values here */})
```

### 

```go
commerceReturn5 := shared.CreateCommerceReturn5Str(string{/* values here */})
```

### 

```go
commerceReturn5 := shared.CreateCommerceReturn5Number(float64{/* values here */})
```

### 

```go
commerceReturn5 := shared.CreateCommerceReturn5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceReturn5.Type {
	case shared.CommerceReturn5TypeCommerceReturn1:
		// commerceReturn5.CommerceReturn1 is populated
	case shared.CommerceReturn5TypeStr:
		// commerceReturn5.Str is populated
	case shared.CommerceReturn5TypeNumber:
		// commerceReturn5.Number is populated
	case shared.CommerceReturn5TypeBoolean:
		// commerceReturn5.Boolean is populated
}
```
