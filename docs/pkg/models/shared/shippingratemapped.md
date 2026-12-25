# ShippingRateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
shippingRateMapped := shared.CreateShippingRateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
shippingRateMapped := shared.CreateShippingRateMappedStr(string{/* values here */})
```

### 

```go
shippingRateMapped := shared.CreateShippingRateMappedNumber(float64{/* values here */})
```

### 

```go
shippingRateMapped := shared.CreateShippingRateMappedBoolean(bool{/* values here */})
```

### 

```go
shippingRateMapped := shared.CreateShippingRateMappedArrayOfShippingRate5([]shared.ShippingRate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingRateMapped.Type {
	case shared.ShippingRateMappedTypeMapOfAny:
		// shippingRateMapped.MapOfAny is populated
	case shared.ShippingRateMappedTypeStr:
		// shippingRateMapped.Str is populated
	case shared.ShippingRateMappedTypeNumber:
		// shippingRateMapped.Number is populated
	case shared.ShippingRateMappedTypeBoolean:
		// shippingRateMapped.Boolean is populated
	case shared.ShippingRateMappedTypeArrayOfShippingRate5:
		// shippingRateMapped.ArrayOfShippingRate5 is populated
}
```
