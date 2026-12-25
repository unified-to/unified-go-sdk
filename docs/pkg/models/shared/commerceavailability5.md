# CommerceAvailability5


## Supported Types

### CommerceAvailability1

```go
commerceAvailability5 := shared.CreateCommerceAvailability5CommerceAvailability1(shared.CommerceAvailability1{/* values here */})
```

### 

```go
commerceAvailability5 := shared.CreateCommerceAvailability5Str(string{/* values here */})
```

### 

```go
commerceAvailability5 := shared.CreateCommerceAvailability5Number(float64{/* values here */})
```

### 

```go
commerceAvailability5 := shared.CreateCommerceAvailability5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceAvailability5.Type {
	case shared.CommerceAvailability5TypeCommerceAvailability1:
		// commerceAvailability5.CommerceAvailability1 is populated
	case shared.CommerceAvailability5TypeStr:
		// commerceAvailability5.Str is populated
	case shared.CommerceAvailability5TypeNumber:
		// commerceAvailability5.Number is populated
	case shared.CommerceAvailability5TypeBoolean:
		// commerceAvailability5.Boolean is populated
}
```
