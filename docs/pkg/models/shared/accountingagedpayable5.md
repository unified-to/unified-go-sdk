# AccountingAgedpayable5


## Supported Types

### AccountingAgedpayable1

```go
accountingAgedpayable5 := shared.CreateAccountingAgedpayable5AccountingAgedpayable1(shared.AccountingAgedpayable1{/* values here */})
```

### 

```go
accountingAgedpayable5 := shared.CreateAccountingAgedpayable5Str(string{/* values here */})
```

### 

```go
accountingAgedpayable5 := shared.CreateAccountingAgedpayable5Number(float64{/* values here */})
```

### 

```go
accountingAgedpayable5 := shared.CreateAccountingAgedpayable5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingAgedpayable5.Type {
	case shared.AccountingAgedpayable5TypeAccountingAgedpayable1:
		// accountingAgedpayable5.AccountingAgedpayable1 is populated
	case shared.AccountingAgedpayable5TypeStr:
		// accountingAgedpayable5.Str is populated
	case shared.AccountingAgedpayable5TypeNumber:
		// accountingAgedpayable5.Number is populated
	case shared.AccountingAgedpayable5TypeBoolean:
		// accountingAgedpayable5.Boolean is populated
}
```
