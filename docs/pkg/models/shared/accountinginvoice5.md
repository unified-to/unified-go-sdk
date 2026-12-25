# AccountingInvoice5


## Supported Types

### AccountingInvoice1

```go
accountingInvoice5 := shared.CreateAccountingInvoice5AccountingInvoice1(shared.AccountingInvoice1{/* values here */})
```

### 

```go
accountingInvoice5 := shared.CreateAccountingInvoice5Str(string{/* values here */})
```

### 

```go
accountingInvoice5 := shared.CreateAccountingInvoice5Number(float64{/* values here */})
```

### 

```go
accountingInvoice5 := shared.CreateAccountingInvoice5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingInvoice5.Type {
	case shared.AccountingInvoice5TypeAccountingInvoice1:
		// accountingInvoice5.AccountingInvoice1 is populated
	case shared.AccountingInvoice5TypeStr:
		// accountingInvoice5.Str is populated
	case shared.AccountingInvoice5TypeNumber:
		// accountingInvoice5.Number is populated
	case shared.AccountingInvoice5TypeBoolean:
		// accountingInvoice5.Boolean is populated
}
```
