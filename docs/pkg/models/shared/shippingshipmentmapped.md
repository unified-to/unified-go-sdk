# ShippingShipmentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
shippingShipmentMapped := shared.CreateShippingShipmentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
shippingShipmentMapped := shared.CreateShippingShipmentMappedStr(string{/* values here */})
```

### 

```go
shippingShipmentMapped := shared.CreateShippingShipmentMappedNumber(float64{/* values here */})
```

### 

```go
shippingShipmentMapped := shared.CreateShippingShipmentMappedBoolean(bool{/* values here */})
```

### 

```go
shippingShipmentMapped := shared.CreateShippingShipmentMappedArrayOfShippingShipment5([]shared.ShippingShipment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingShipmentMapped.Type {
	case shared.ShippingShipmentMappedTypeMapOfAny:
		// shippingShipmentMapped.MapOfAny is populated
	case shared.ShippingShipmentMappedTypeStr:
		// shippingShipmentMapped.Str is populated
	case shared.ShippingShipmentMappedTypeNumber:
		// shippingShipmentMapped.Number is populated
	case shared.ShippingShipmentMappedTypeBoolean:
		// shippingShipmentMapped.Boolean is populated
	case shared.ShippingShipmentMappedTypeArrayOfShippingShipment5:
		// shippingShipmentMapped.ArrayOfShippingShipment5 is populated
}
```
