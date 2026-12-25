# ShippingCarrierMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
shippingCarrierMapped := shared.CreateShippingCarrierMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
shippingCarrierMapped := shared.CreateShippingCarrierMappedStr(string{/* values here */})
```

### 

```go
shippingCarrierMapped := shared.CreateShippingCarrierMappedNumber(float64{/* values here */})
```

### 

```go
shippingCarrierMapped := shared.CreateShippingCarrierMappedBoolean(bool{/* values here */})
```

### 

```go
shippingCarrierMapped := shared.CreateShippingCarrierMappedArrayOfShippingCarrier5([]shared.ShippingCarrier5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingCarrierMapped.Type {
	case shared.ShippingCarrierMappedTypeMapOfAny:
		// shippingCarrierMapped.MapOfAny is populated
	case shared.ShippingCarrierMappedTypeStr:
		// shippingCarrierMapped.Str is populated
	case shared.ShippingCarrierMappedTypeNumber:
		// shippingCarrierMapped.Number is populated
	case shared.ShippingCarrierMappedTypeBoolean:
		// shippingCarrierMapped.Boolean is populated
	case shared.ShippingCarrierMappedTypeArrayOfShippingCarrier5:
		// shippingCarrierMapped.ArrayOfShippingCarrier5 is populated
}
```
