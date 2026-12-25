# ShippingTrackingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
shippingTrackingMapped := shared.CreateShippingTrackingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
shippingTrackingMapped := shared.CreateShippingTrackingMappedStr(string{/* values here */})
```

### 

```go
shippingTrackingMapped := shared.CreateShippingTrackingMappedNumber(float64{/* values here */})
```

### 

```go
shippingTrackingMapped := shared.CreateShippingTrackingMappedBoolean(bool{/* values here */})
```

### 

```go
shippingTrackingMapped := shared.CreateShippingTrackingMappedArrayOfShippingTracking5([]shared.ShippingTracking5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingTrackingMapped.Type {
	case shared.ShippingTrackingMappedTypeMapOfAny:
		// shippingTrackingMapped.MapOfAny is populated
	case shared.ShippingTrackingMappedTypeStr:
		// shippingTrackingMapped.Str is populated
	case shared.ShippingTrackingMappedTypeNumber:
		// shippingTrackingMapped.Number is populated
	case shared.ShippingTrackingMappedTypeBoolean:
		// shippingTrackingMapped.Boolean is populated
	case shared.ShippingTrackingMappedTypeArrayOfShippingTracking5:
		// shippingTrackingMapped.ArrayOfShippingTracking5 is populated
}
```
