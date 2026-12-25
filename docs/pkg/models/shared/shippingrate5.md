# ShippingRate5


## Supported Types

### ShippingRate1

```go
shippingRate5 := shared.CreateShippingRate5ShippingRate1(shared.ShippingRate1{/* values here */})
```

### 

```go
shippingRate5 := shared.CreateShippingRate5Str(string{/* values here */})
```

### 

```go
shippingRate5 := shared.CreateShippingRate5Number(float64{/* values here */})
```

### 

```go
shippingRate5 := shared.CreateShippingRate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingRate5.Type {
	case shared.ShippingRate5TypeShippingRate1:
		// shippingRate5.ShippingRate1 is populated
	case shared.ShippingRate5TypeStr:
		// shippingRate5.Str is populated
	case shared.ShippingRate5TypeNumber:
		// shippingRate5.Number is populated
	case shared.ShippingRate5TypeBoolean:
		// shippingRate5.Boolean is populated
}
```
