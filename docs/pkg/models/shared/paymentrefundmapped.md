# PaymentRefundMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
paymentRefundMapped := shared.CreatePaymentRefundMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
paymentRefundMapped := shared.CreatePaymentRefundMappedStr(string{/* values here */})
```

### 

```go
paymentRefundMapped := shared.CreatePaymentRefundMappedNumber(float64{/* values here */})
```

### 

```go
paymentRefundMapped := shared.CreatePaymentRefundMappedBoolean(bool{/* values here */})
```

### 

```go
paymentRefundMapped := shared.CreatePaymentRefundMappedArrayOfPaymentRefund5([]shared.PaymentRefund5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentRefundMapped.Type {
	case shared.PaymentRefundMappedTypeMapOfAny:
		// paymentRefundMapped.MapOfAny is populated
	case shared.PaymentRefundMappedTypeStr:
		// paymentRefundMapped.Str is populated
	case shared.PaymentRefundMappedTypeNumber:
		// paymentRefundMapped.Number is populated
	case shared.PaymentRefundMappedTypeBoolean:
		// paymentRefundMapped.Boolean is populated
	case shared.PaymentRefundMappedTypeArrayOfPaymentRefund5:
		// paymentRefundMapped.ArrayOfPaymentRefund5 is populated
}
```
