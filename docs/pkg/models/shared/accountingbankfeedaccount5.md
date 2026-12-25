# AccountingBankfeedaccount5


## Supported Types

### AccountingBankfeedaccount1

```go
accountingBankfeedaccount5 := shared.CreateAccountingBankfeedaccount5AccountingBankfeedaccount1(shared.AccountingBankfeedaccount1{/* values here */})
```

### 

```go
accountingBankfeedaccount5 := shared.CreateAccountingBankfeedaccount5Str(string{/* values here */})
```

### 

```go
accountingBankfeedaccount5 := shared.CreateAccountingBankfeedaccount5Number(float64{/* values here */})
```

### 

```go
accountingBankfeedaccount5 := shared.CreateAccountingBankfeedaccount5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBankfeedaccount5.Type {
	case shared.AccountingBankfeedaccount5TypeAccountingBankfeedaccount1:
		// accountingBankfeedaccount5.AccountingBankfeedaccount1 is populated
	case shared.AccountingBankfeedaccount5TypeStr:
		// accountingBankfeedaccount5.Str is populated
	case shared.AccountingBankfeedaccount5TypeNumber:
		// accountingBankfeedaccount5.Number is populated
	case shared.AccountingBankfeedaccount5TypeBoolean:
		// accountingBankfeedaccount5.Boolean is populated
}
```
