# AccountingExpense5


## Supported Types

### AccountingExpense1

```go
accountingExpense5 := shared.CreateAccountingExpense5AccountingExpense1(shared.AccountingExpense1{/* values here */})
```

### 

```go
accountingExpense5 := shared.CreateAccountingExpense5Str(string{/* values here */})
```

### 

```go
accountingExpense5 := shared.CreateAccountingExpense5Number(float64{/* values here */})
```

### 

```go
accountingExpense5 := shared.CreateAccountingExpense5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingExpense5.Type {
	case shared.AccountingExpense5TypeAccountingExpense1:
		// accountingExpense5.AccountingExpense1 is populated
	case shared.AccountingExpense5TypeStr:
		// accountingExpense5.Str is populated
	case shared.AccountingExpense5TypeNumber:
		// accountingExpense5.Number is populated
	case shared.AccountingExpense5TypeBoolean:
		// accountingExpense5.Boolean is populated
}
```
