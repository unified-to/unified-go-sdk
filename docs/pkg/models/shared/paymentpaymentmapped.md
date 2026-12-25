# PaymentPaymentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
paymentPaymentMapped := shared.CreatePaymentPaymentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
paymentPaymentMapped := shared.CreatePaymentPaymentMappedStr(string{/* values here */})
```

### 

```go
paymentPaymentMapped := shared.CreatePaymentPaymentMappedNumber(float64{/* values here */})
```

### 

```go
paymentPaymentMapped := shared.CreatePaymentPaymentMappedBoolean(bool{/* values here */})
```

### 

```go
paymentPaymentMapped := shared.CreatePaymentPaymentMappedArrayOfPaymentPayment5([]shared.PaymentPayment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentPaymentMapped.Type {
	case shared.PaymentPaymentMappedTypeMapOfAny:
		// paymentPaymentMapped.MapOfAny is populated
	case shared.PaymentPaymentMappedTypeStr:
		// paymentPaymentMapped.Str is populated
	case shared.PaymentPaymentMappedTypeNumber:
		// paymentPaymentMapped.Number is populated
	case shared.PaymentPaymentMappedTypeBoolean:
		// paymentPaymentMapped.Boolean is populated
	case shared.PaymentPaymentMappedTypeArrayOfPaymentPayment5:
		// paymentPaymentMapped.ArrayOfPaymentPayment5 is populated
}
```
