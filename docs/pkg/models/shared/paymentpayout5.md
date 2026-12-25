# PaymentPayout5


## Supported Types

### PaymentPayout1

```go
paymentPayout5 := shared.CreatePaymentPayout5PaymentPayout1(shared.PaymentPayout1{/* values here */})
```

### 

```go
paymentPayout5 := shared.CreatePaymentPayout5Str(string{/* values here */})
```

### 

```go
paymentPayout5 := shared.CreatePaymentPayout5Number(float64{/* values here */})
```

### 

```go
paymentPayout5 := shared.CreatePaymentPayout5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch paymentPayout5.Type {
	case shared.PaymentPayout5TypePaymentPayout1:
		// paymentPayout5.PaymentPayout1 is populated
	case shared.PaymentPayout5TypeStr:
		// paymentPayout5.Str is populated
	case shared.PaymentPayout5TypeNumber:
		// paymentPayout5.Number is populated
	case shared.PaymentPayout5TypeBoolean:
		// paymentPayout5.Boolean is populated
}
```
