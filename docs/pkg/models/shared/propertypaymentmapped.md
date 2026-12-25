# PropertyPaymentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyPaymentMapped := shared.CreatePropertyPaymentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyPaymentMapped := shared.CreatePropertyPaymentMappedStr(string{/* values here */})
```

### 

```go
propertyPaymentMapped := shared.CreatePropertyPaymentMappedNumber(float64{/* values here */})
```

### 

```go
propertyPaymentMapped := shared.CreatePropertyPaymentMappedBoolean(bool{/* values here */})
```

### 

```go
propertyPaymentMapped := shared.CreatePropertyPaymentMappedArrayOfPropertyPayment5([]shared.PropertyPayment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyPaymentMapped.Type {
	case shared.PropertyPaymentMappedTypeMapOfAny:
		// propertyPaymentMapped.MapOfAny is populated
	case shared.PropertyPaymentMappedTypeStr:
		// propertyPaymentMapped.Str is populated
	case shared.PropertyPaymentMappedTypeNumber:
		// propertyPaymentMapped.Number is populated
	case shared.PropertyPaymentMappedTypeBoolean:
		// propertyPaymentMapped.Boolean is populated
	case shared.PropertyPaymentMappedTypeArrayOfPropertyPayment5:
		// propertyPaymentMapped.ArrayOfPropertyPayment5 is populated
}
```
