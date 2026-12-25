# CommerceLocation5


## Supported Types

### CommerceLocation1

```go
commerceLocation5 := shared.CreateCommerceLocation5CommerceLocation1(shared.CommerceLocation1{/* values here */})
```

### 

```go
commerceLocation5 := shared.CreateCommerceLocation5Str(string{/* values here */})
```

### 

```go
commerceLocation5 := shared.CreateCommerceLocation5Number(float64{/* values here */})
```

### 

```go
commerceLocation5 := shared.CreateCommerceLocation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceLocation5.Type {
	case shared.CommerceLocation5TypeCommerceLocation1:
		// commerceLocation5.CommerceLocation1 is populated
	case shared.CommerceLocation5TypeStr:
		// commerceLocation5.Str is populated
	case shared.CommerceLocation5TypeNumber:
		// commerceLocation5.Number is populated
	case shared.CommerceLocation5TypeBoolean:
		// commerceLocation5.Boolean is populated
}
```
