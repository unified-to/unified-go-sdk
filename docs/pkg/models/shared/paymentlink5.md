# PaymentLink5


## Supported Types

### PaymentLink1

```go
paymentLink5 := shared.CreatePaymentLink5PaymentLink1(shared.PaymentLink1{/* values here */})
```

### 

```go
paymentLink5 := shared.CreatePaymentLink5Str(string{/* values here */})
```

### 

```go
paymentLink5 := shared.CreatePaymentLink5Number(float64{/* values here */})
```

### 

```go
paymentLink5 := shared.CreatePaymentLink5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentLink5.Type {
	case shared.PaymentLink5TypePaymentLink1:
		// paymentLink5.PaymentLink1 is populated
	case shared.PaymentLink5TypeStr:
		// paymentLink5.Str is populated
	case shared.PaymentLink5TypeNumber:
		// paymentLink5.Number is populated
	case shared.PaymentLink5TypeBoolean:
		// paymentLink5.Boolean is populated
}
```
