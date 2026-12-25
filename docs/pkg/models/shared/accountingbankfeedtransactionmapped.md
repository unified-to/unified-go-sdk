# AccountingBankfeedtransactionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingBankfeedtransactionMapped := shared.CreateAccountingBankfeedtransactionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingBankfeedtransactionMapped := shared.CreateAccountingBankfeedtransactionMappedStr(string{/* values here */})
```

### 

```go
accountingBankfeedtransactionMapped := shared.CreateAccountingBankfeedtransactionMappedNumber(float64{/* values here */})
```

### 

```go
accountingBankfeedtransactionMapped := shared.CreateAccountingBankfeedtransactionMappedBoolean(bool{/* values here */})
```

### 

```go
accountingBankfeedtransactionMapped := shared.CreateAccountingBankfeedtransactionMappedArrayOfAccountingBankfeedtransaction5([]shared.AccountingBankfeedtransaction5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBankfeedtransactionMapped.Type {
	case shared.AccountingBankfeedtransactionMappedTypeMapOfAny:
		// accountingBankfeedtransactionMapped.MapOfAny is populated
	case shared.AccountingBankfeedtransactionMappedTypeStr:
		// accountingBankfeedtransactionMapped.Str is populated
	case shared.AccountingBankfeedtransactionMappedTypeNumber:
		// accountingBankfeedtransactionMapped.Number is populated
	case shared.AccountingBankfeedtransactionMappedTypeBoolean:
		// accountingBankfeedtransactionMapped.Boolean is populated
	case shared.AccountingBankfeedtransactionMappedTypeArrayOfAccountingBankfeedtransaction5:
		// accountingBankfeedtransactionMapped.ArrayOfAccountingBankfeedtransaction5 is populated
}
```
