# AccountingCashflow5


## Supported Types

### AccountingCashflow1

```go
accountingCashflow5 := shared.CreateAccountingCashflow5AccountingCashflow1(shared.AccountingCashflow1{/* values here */})
```

### 

```go
accountingCashflow5 := shared.CreateAccountingCashflow5Str(string{/* values here */})
```

### 

```go
accountingCashflow5 := shared.CreateAccountingCashflow5Number(float64{/* values here */})
```

### 

```go
accountingCashflow5 := shared.CreateAccountingCashflow5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingCashflow5.Type {
	case shared.AccountingCashflow5TypeAccountingCashflow1:
		// accountingCashflow5.AccountingCashflow1 is populated
	case shared.AccountingCashflow5TypeStr:
		// accountingCashflow5.Str is populated
	case shared.AccountingCashflow5TypeNumber:
		// accountingCashflow5.Number is populated
	case shared.AccountingCashflow5TypeBoolean:
		// accountingCashflow5.Boolean is populated
}
```
