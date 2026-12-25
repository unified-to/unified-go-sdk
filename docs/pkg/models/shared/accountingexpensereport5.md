# AccountingExpensereport5


## Supported Types

### AccountingExpensereport1

```go
accountingExpensereport5 := shared.CreateAccountingExpensereport5AccountingExpensereport1(shared.AccountingExpensereport1{/* values here */})
```

### 

```go
accountingExpensereport5 := shared.CreateAccountingExpensereport5Str(string{/* values here */})
```

### 

```go
accountingExpensereport5 := shared.CreateAccountingExpensereport5Number(float64{/* values here */})
```

### 

```go
accountingExpensereport5 := shared.CreateAccountingExpensereport5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingExpensereport5.Type {
	case shared.AccountingExpensereport5TypeAccountingExpensereport1:
		// accountingExpensereport5.AccountingExpensereport1 is populated
	case shared.AccountingExpensereport5TypeStr:
		// accountingExpensereport5.Str is populated
	case shared.AccountingExpensereport5TypeNumber:
		// accountingExpensereport5.Number is populated
	case shared.AccountingExpensereport5TypeBoolean:
		// accountingExpensereport5.Boolean is populated
}
```
