# PaymentRefund5


## Supported Types

### PaymentRefund1

```go
paymentRefund5 := shared.CreatePaymentRefund5PaymentRefund1(shared.PaymentRefund1{/* values here */})
```

### 

```go
paymentRefund5 := shared.CreatePaymentRefund5Str(string{/* values here */})
```

### 

```go
paymentRefund5 := shared.CreatePaymentRefund5Number(float64{/* values here */})
```

### 

```go
paymentRefund5 := shared.CreatePaymentRefund5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentRefund5.Type {
	case shared.PaymentRefund5TypePaymentRefund1:
		// paymentRefund5.PaymentRefund1 is populated
	case shared.PaymentRefund5TypeStr:
		// paymentRefund5.Str is populated
	case shared.PaymentRefund5TypeNumber:
		// paymentRefund5.Number is populated
	case shared.PaymentRefund5TypeBoolean:
		// paymentRefund5.Boolean is populated
}
```
