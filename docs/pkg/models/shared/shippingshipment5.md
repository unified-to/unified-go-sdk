# ShippingShipment5


## Supported Types

### ShippingShipment1

```go
shippingShipment5 := shared.CreateShippingShipment5ShippingShipment1(shared.ShippingShipment1{/* values here */})
```

### 

```go
shippingShipment5 := shared.CreateShippingShipment5Str(string{/* values here */})
```

### 

```go
shippingShipment5 := shared.CreateShippingShipment5Number(float64{/* values here */})
```

### 

```go
shippingShipment5 := shared.CreateShippingShipment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingShipment5.Type {
	case shared.ShippingShipment5TypeShippingShipment1:
		// shippingShipment5.ShippingShipment1 is populated
	case shared.ShippingShipment5TypeStr:
		// shippingShipment5.Str is populated
	case shared.ShippingShipment5TypeNumber:
		// shippingShipment5.Number is populated
	case shared.ShippingShipment5TypeBoolean:
		// shippingShipment5.Boolean is populated
}
```
