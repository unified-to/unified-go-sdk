# AccountingBankfeedtransaction5


## Supported Types

### AccountingBankfeedtransaction1

```go
accountingBankfeedtransaction5 := shared.CreateAccountingBankfeedtransaction5AccountingBankfeedtransaction1(shared.AccountingBankfeedtransaction1{/* values here */})
```

### 

```go
accountingBankfeedtransaction5 := shared.CreateAccountingBankfeedtransaction5Str(string{/* values here */})
```

### 

```go
accountingBankfeedtransaction5 := shared.CreateAccountingBankfeedtransaction5Number(float64{/* values here */})
```

### 

```go
accountingBankfeedtransaction5 := shared.CreateAccountingBankfeedtransaction5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBankfeedtransaction5.Type {
	case shared.AccountingBankfeedtransaction5TypeAccountingBankfeedtransaction1:
		// accountingBankfeedtransaction5.AccountingBankfeedtransaction1 is populated
	case shared.AccountingBankfeedtransaction5TypeStr:
		// accountingBankfeedtransaction5.Str is populated
	case shared.AccountingBankfeedtransaction5TypeNumber:
		// accountingBankfeedtransaction5.Number is populated
	case shared.AccountingBankfeedtransaction5TypeBoolean:
		// accountingBankfeedtransaction5.Boolean is populated
}
```
