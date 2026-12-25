# CommerceItemvariant5


## Supported Types

### CommerceItemvariant1

```go
commerceItemvariant5 := shared.CreateCommerceItemvariant5CommerceItemvariant1(shared.CommerceItemvariant1{/* values here */})
```

### 

```go
commerceItemvariant5 := shared.CreateCommerceItemvariant5Str(string{/* values here */})
```

### 

```go
commerceItemvariant5 := shared.CreateCommerceItemvariant5Number(float64{/* values here */})
```

### 

```go
commerceItemvariant5 := shared.CreateCommerceItemvariant5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceItemvariant5.Type {
	case shared.CommerceItemvariant5TypeCommerceItemvariant1:
		// commerceItemvariant5.CommerceItemvariant1 is populated
	case shared.CommerceItemvariant5TypeStr:
		// commerceItemvariant5.Str is populated
	case shared.CommerceItemvariant5TypeNumber:
		// commerceItemvariant5.Number is populated
	case shared.CommerceItemvariant5TypeBoolean:
		// commerceItemvariant5.Boolean is populated
}
```
