# PaymentLinkMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
paymentLinkMapped := shared.CreatePaymentLinkMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
paymentLinkMapped := shared.CreatePaymentLinkMappedStr(string{/* values here */})
```

### 

```go
paymentLinkMapped := shared.CreatePaymentLinkMappedNumber(float64{/* values here */})
```

### 

```go
paymentLinkMapped := shared.CreatePaymentLinkMappedBoolean(bool{/* values here */})
```

### 

```go
paymentLinkMapped := shared.CreatePaymentLinkMappedArrayOfPaymentLink5([]shared.PaymentLink5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentLinkMapped.Type {
	case shared.PaymentLinkMappedTypeMapOfAny:
		// paymentLinkMapped.MapOfAny is populated
	case shared.PaymentLinkMappedTypeStr:
		// paymentLinkMapped.Str is populated
	case shared.PaymentLinkMappedTypeNumber:
		// paymentLinkMapped.Number is populated
	case shared.PaymentLinkMappedTypeBoolean:
		// paymentLinkMapped.Boolean is populated
	case shared.PaymentLinkMappedTypeArrayOfPaymentLink5:
		// paymentLinkMapped.ArrayOfPaymentLink5 is populated
}
```
