# AccountingBalancesheet5


## Supported Types

### AccountingBalancesheet1

```go
accountingBalancesheet5 := shared.CreateAccountingBalancesheet5AccountingBalancesheet1(shared.AccountingBalancesheet1{/* values here */})
```

### 

```go
accountingBalancesheet5 := shared.CreateAccountingBalancesheet5Str(string{/* values here */})
```

### 

```go
accountingBalancesheet5 := shared.CreateAccountingBalancesheet5Number(float64{/* values here */})
```

### 

```go
accountingBalancesheet5 := shared.CreateAccountingBalancesheet5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBalancesheet5.Type {
	case shared.AccountingBalancesheet5TypeAccountingBalancesheet1:
		// accountingBalancesheet5.AccountingBalancesheet1 is populated
	case shared.AccountingBalancesheet5TypeStr:
		// accountingBalancesheet5.Str is populated
	case shared.AccountingBalancesheet5TypeNumber:
		// accountingBalancesheet5.Number is populated
	case shared.AccountingBalancesheet5TypeBoolean:
		// accountingBalancesheet5.Boolean is populated
}
```
