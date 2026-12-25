# PaymentPayoutMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
paymentPayoutMapped := shared.CreatePaymentPayoutMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
paymentPayoutMapped := shared.CreatePaymentPayoutMappedStr(string{/* values here */})
```

### 

```go
paymentPayoutMapped := shared.CreatePaymentPayoutMappedNumber(float64{/* values here */})
```

### 

```go
paymentPayoutMapped := shared.CreatePaymentPayoutMappedBoolean(bool{/* values here */})
```

### 

```go
paymentPayoutMapped := shared.CreatePaymentPayoutMappedArrayOfPaymentPayout5([]shared.PaymentPayout5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentPayoutMapped.Type {
	case shared.PaymentPayoutMappedTypeMapOfAny:
		// paymentPayoutMapped.MapOfAny is populated
	case shared.PaymentPayoutMappedTypeStr:
		// paymentPayoutMapped.Str is populated
	case shared.PaymentPayoutMappedTypeNumber:
		// paymentPayoutMapped.Number is populated
	case shared.PaymentPayoutMappedTypeBoolean:
		// paymentPayoutMapped.Boolean is populated
	case shared.PaymentPayoutMappedTypeArrayOfPaymentPayout5:
		// paymentPayoutMapped.ArrayOfPaymentPayout5 is populated
}
```
