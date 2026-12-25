# ShippingTracking5


## Supported Types

### ShippingTracking1

```go
shippingTracking5 := shared.CreateShippingTracking5ShippingTracking1(shared.ShippingTracking1{/* values here */})
```

### 

```go
shippingTracking5 := shared.CreateShippingTracking5Str(string{/* values here */})
```

### 

```go
shippingTracking5 := shared.CreateShippingTracking5Number(float64{/* values here */})
```

### 

```go
shippingTracking5 := shared.CreateShippingTracking5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingTracking5.Type {
	case shared.ShippingTracking5TypeShippingTracking1:
		// shippingTracking5.ShippingTracking1 is populated
	case shared.ShippingTracking5TypeStr:
		// shippingTracking5.Str is populated
	case shared.ShippingTracking5TypeNumber:
		// shippingTracking5.Number is populated
	case shared.ShippingTracking5TypeBoolean:
		// shippingTracking5.Boolean is populated
}
```
