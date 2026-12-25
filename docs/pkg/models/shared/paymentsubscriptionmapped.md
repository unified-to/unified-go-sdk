# PaymentSubscriptionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
paymentSubscriptionMapped := shared.CreatePaymentSubscriptionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
paymentSubscriptionMapped := shared.CreatePaymentSubscriptionMappedStr(string{/* values here */})
```

### 

```go
paymentSubscriptionMapped := shared.CreatePaymentSubscriptionMappedNumber(float64{/* values here */})
```

### 

```go
paymentSubscriptionMapped := shared.CreatePaymentSubscriptionMappedBoolean(bool{/* values here */})
```

### 

```go
paymentSubscriptionMapped := shared.CreatePaymentSubscriptionMappedArrayOfPaymentSubscription5([]shared.PaymentSubscription5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentSubscriptionMapped.Type {
	case shared.PaymentSubscriptionMappedTypeMapOfAny:
		// paymentSubscriptionMapped.MapOfAny is populated
	case shared.PaymentSubscriptionMappedTypeStr:
		// paymentSubscriptionMapped.Str is populated
	case shared.PaymentSubscriptionMappedTypeNumber:
		// paymentSubscriptionMapped.Number is populated
	case shared.PaymentSubscriptionMappedTypeBoolean:
		// paymentSubscriptionMapped.Boolean is populated
	case shared.PaymentSubscriptionMappedTypeArrayOfPaymentSubscription5:
		// paymentSubscriptionMapped.ArrayOfPaymentSubscription5 is populated
}
```
