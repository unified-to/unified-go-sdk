# AccountingPaymentterm5


## Supported Types

### AccountingPaymentterm1

```go
accountingPaymentterm5 := shared.CreateAccountingPaymentterm5AccountingPaymentterm1(shared.AccountingPaymentterm1{/* values here */})
```

### 

```go
accountingPaymentterm5 := shared.CreateAccountingPaymentterm5Str(string{/* values here */})
```

### 

```go
accountingPaymentterm5 := shared.CreateAccountingPaymentterm5Number(float64{/* values here */})
```

### 

```go
accountingPaymentterm5 := shared.CreateAccountingPaymentterm5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingPaymentterm5.Type {
	case shared.AccountingPaymentterm5TypeAccountingPaymentterm1:
		// accountingPaymentterm5.AccountingPaymentterm1 is populated
	case shared.AccountingPaymentterm5TypeStr:
		// accountingPaymentterm5.Str is populated
	case shared.AccountingPaymentterm5TypeNumber:
		// accountingPaymentterm5.Number is populated
	case shared.AccountingPaymentterm5TypeBoolean:
		// accountingPaymentterm5.Boolean is populated
}
```
