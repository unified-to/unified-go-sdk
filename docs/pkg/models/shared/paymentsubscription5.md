# PaymentSubscription5


## Supported Types

### PaymentSubscription1

```go
paymentSubscription5 := shared.CreatePaymentSubscription5PaymentSubscription1(shared.PaymentSubscription1{/* values here */})
```

### 

```go
paymentSubscription5 := shared.CreatePaymentSubscription5Str(string{/* values here */})
```

### 

```go
paymentSubscription5 := shared.CreatePaymentSubscription5Number(float64{/* values here */})
```

### 

```go
paymentSubscription5 := shared.CreatePaymentSubscription5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentSubscription5.Type {
	case shared.PaymentSubscription5TypePaymentSubscription1:
		// paymentSubscription5.PaymentSubscription1 is populated
	case shared.PaymentSubscription5TypeStr:
		// paymentSubscription5.Str is populated
	case shared.PaymentSubscription5TypeNumber:
		// paymentSubscription5.Number is populated
	case shared.PaymentSubscription5TypeBoolean:
		// paymentSubscription5.Boolean is populated
}
```
