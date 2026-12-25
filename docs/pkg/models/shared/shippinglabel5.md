# ShippingLabel5


## Supported Types

### ShippingLabel1

```go
shippingLabel5 := shared.CreateShippingLabel5ShippingLabel1(shared.ShippingLabel1{/* values here */})
```

### 

```go
shippingLabel5 := shared.CreateShippingLabel5Str(string{/* values here */})
```

### 

```go
shippingLabel5 := shared.CreateShippingLabel5Number(float64{/* values here */})
```

### 

```go
shippingLabel5 := shared.CreateShippingLabel5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingLabel5.Type {
	case shared.ShippingLabel5TypeShippingLabel1:
		// shippingLabel5.ShippingLabel1 is populated
	case shared.ShippingLabel5TypeStr:
		// shippingLabel5.Str is populated
	case shared.ShippingLabel5TypeNumber:
		// shippingLabel5.Number is populated
	case shared.ShippingLabel5TypeBoolean:
		// shippingLabel5.Boolean is populated
}
```
