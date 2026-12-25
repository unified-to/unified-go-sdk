# ShippingLabelMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
shippingLabelMapped := shared.CreateShippingLabelMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
shippingLabelMapped := shared.CreateShippingLabelMappedStr(string{/* values here */})
```

### 

```go
shippingLabelMapped := shared.CreateShippingLabelMappedNumber(float64{/* values here */})
```

### 

```go
shippingLabelMapped := shared.CreateShippingLabelMappedBoolean(bool{/* values here */})
```

### 

```go
shippingLabelMapped := shared.CreateShippingLabelMappedArrayOfShippingLabel5([]shared.ShippingLabel5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch shippingLabelMapped.Type {
	case shared.ShippingLabelMappedTypeMapOfAny:
		// shippingLabelMapped.MapOfAny is populated
	case shared.ShippingLabelMappedTypeStr:
		// shippingLabelMapped.Str is populated
	case shared.ShippingLabelMappedTypeNumber:
		// shippingLabelMapped.Number is populated
	case shared.ShippingLabelMappedTypeBoolean:
		// shippingLabelMapped.Boolean is populated
	case shared.ShippingLabelMappedTypeArrayOfShippingLabel5:
		// shippingLabelMapped.ArrayOfShippingLabel5 is populated
}
```
