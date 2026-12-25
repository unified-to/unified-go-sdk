# CommerceReview5


## Supported Types

### CommerceReview1

```go
commerceReview5 := shared.CreateCommerceReview5CommerceReview1(shared.CommerceReview1{/* values here */})
```

### 

```go
commerceReview5 := shared.CreateCommerceReview5Str(string{/* values here */})
```

### 

```go
commerceReview5 := shared.CreateCommerceReview5Number(float64{/* values here */})
```

### 

```go
commerceReview5 := shared.CreateCommerceReview5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceReview5.Type {
	case shared.CommerceReview5TypeCommerceReview1:
		// commerceReview5.CommerceReview1 is populated
	case shared.CommerceReview5TypeStr:
		// commerceReview5.Str is populated
	case shared.CommerceReview5TypeNumber:
		// commerceReview5.Number is populated
	case shared.CommerceReview5TypeBoolean:
		// commerceReview5.Boolean is populated
}
```
