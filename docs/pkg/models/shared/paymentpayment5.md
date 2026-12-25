# PaymentPayment5


## Supported Types

### PaymentPayment1

```go
paymentPayment5 := shared.CreatePaymentPayment5PaymentPayment1(shared.PaymentPayment1{/* values here */})
```

### 

```go
paymentPayment5 := shared.CreatePaymentPayment5Str(string{/* values here */})
```

### 

```go
paymentPayment5 := shared.CreatePaymentPayment5Number(float64{/* values here */})
```

### 

```go
paymentPayment5 := shared.CreatePaymentPayment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentPayment5.Type {
	case shared.PaymentPayment5TypePaymentPayment1:
		// paymentPayment5.PaymentPayment1 is populated
	case shared.PaymentPayment5TypeStr:
		// paymentPayment5.Str is populated
	case shared.PaymentPayment5TypeNumber:
		// paymentPayment5.Number is populated
	case shared.PaymentPayment5TypeBoolean:
		// paymentPayment5.Boolean is populated
}
```
