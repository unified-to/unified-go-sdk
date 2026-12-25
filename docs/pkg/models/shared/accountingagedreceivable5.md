# AccountingAgedreceivable5


## Supported Types

### AccountingAgedreceivable1

```go
accountingAgedreceivable5 := shared.CreateAccountingAgedreceivable5AccountingAgedreceivable1(shared.AccountingAgedreceivable1{/* values here */})
```

### 

```go
accountingAgedreceivable5 := shared.CreateAccountingAgedreceivable5Str(string{/* values here */})
```

### 

```go
accountingAgedreceivable5 := shared.CreateAccountingAgedreceivable5Number(float64{/* values here */})
```

### 

```go
accountingAgedreceivable5 := shared.CreateAccountingAgedreceivable5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingAgedreceivable5.Type {
	case shared.AccountingAgedreceivable5TypeAccountingAgedreceivable1:
		// accountingAgedreceivable5.AccountingAgedreceivable1 is populated
	case shared.AccountingAgedreceivable5TypeStr:
		// accountingAgedreceivable5.Str is populated
	case shared.AccountingAgedreceivable5TypeNumber:
		// accountingAgedreceivable5.Number is populated
	case shared.AccountingAgedreceivable5TypeBoolean:
		// accountingAgedreceivable5.Boolean is populated
}
```
