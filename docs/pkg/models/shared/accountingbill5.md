# AccountingBill5


## Supported Types

### AccountingBill1

```go
accountingBill5 := shared.CreateAccountingBill5AccountingBill1(shared.AccountingBill1{/* values here */})
```

### 

```go
accountingBill5 := shared.CreateAccountingBill5Str(string{/* values here */})
```

### 

```go
accountingBill5 := shared.CreateAccountingBill5Number(float64{/* values here */})
```

### 

```go
accountingBill5 := shared.CreateAccountingBill5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBill5.Type {
	case shared.AccountingBill5TypeAccountingBill1:
		// accountingBill5.AccountingBill1 is populated
	case shared.AccountingBill5TypeStr:
		// accountingBill5.Str is populated
	case shared.AccountingBill5TypeNumber:
		// accountingBill5.Number is populated
	case shared.AccountingBill5TypeBoolean:
		// accountingBill5.Boolean is populated
}
```
