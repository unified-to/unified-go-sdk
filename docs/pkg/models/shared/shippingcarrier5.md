# ShippingCarrier5


## Supported Types

### ShippingCarrier1

```go
shippingCarrier5 := shared.CreateShippingCarrier5ShippingCarrier1(shared.ShippingCarrier1{/* values here */})
```

### 

```go
shippingCarrier5 := shared.CreateShippingCarrier5Str(string{/* values here */})
```

### 

```go
shippingCarrier5 := shared.CreateShippingCarrier5Number(float64{/* values here */})
```

### 

```go
shippingCarrier5 := shared.CreateShippingCarrier5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingCarrier5.Type {
	case shared.ShippingCarrier5TypeShippingCarrier1:
		// shippingCarrier5.ShippingCarrier1 is populated
	case shared.ShippingCarrier5TypeStr:
		// shippingCarrier5.Str is populated
	case shared.ShippingCarrier5TypeNumber:
		// shippingCarrier5.Number is populated
	case shared.ShippingCarrier5TypeBoolean:
		// shippingCarrier5.Boolean is populated
}
```
