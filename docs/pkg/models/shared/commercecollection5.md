# CommerceCollection5


## Supported Types

### CommerceCollection1

```go
commerceCollection5 := shared.CreateCommerceCollection5CommerceCollection1(shared.CommerceCollection1{/* values here */})
```

### 

```go
commerceCollection5 := shared.CreateCommerceCollection5Str(string{/* values here */})
```

### 

```go
commerceCollection5 := shared.CreateCommerceCollection5Number(float64{/* values here */})
```

### 

```go
commerceCollection5 := shared.CreateCommerceCollection5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceCollection5.Type {
	case shared.CommerceCollection5TypeCommerceCollection1:
		// commerceCollection5.CommerceCollection1 is populated
	case shared.CommerceCollection5TypeStr:
		// commerceCollection5.Str is populated
	case shared.CommerceCollection5TypeNumber:
		// commerceCollection5.Number is populated
	case shared.CommerceCollection5TypeBoolean:
		// commerceCollection5.Boolean is populated
}
```
