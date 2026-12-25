# AccountingTransaction5


## Supported Types

### AccountingTransaction1

```go
accountingTransaction5 := shared.CreateAccountingTransaction5AccountingTransaction1(shared.AccountingTransaction1{/* values here */})
```

### 

```go
accountingTransaction5 := shared.CreateAccountingTransaction5Str(string{/* values here */})
```

### 

```go
accountingTransaction5 := shared.CreateAccountingTransaction5Number(float64{/* values here */})
```

### 

```go
accountingTransaction5 := shared.CreateAccountingTransaction5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingTransaction5.Type {
	case shared.AccountingTransaction5TypeAccountingTransaction1:
		// accountingTransaction5.AccountingTransaction1 is populated
	case shared.AccountingTransaction5TypeStr:
		// accountingTransaction5.Str is populated
	case shared.AccountingTransaction5TypeNumber:
		// accountingTransaction5.Number is populated
	case shared.AccountingTransaction5TypeBoolean:
		// accountingTransaction5.Boolean is populated
}
```
