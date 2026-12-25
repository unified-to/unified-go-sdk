# AccountingBankfeedaccountMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingBankfeedaccountMapped := shared.CreateAccountingBankfeedaccountMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingBankfeedaccountMapped := shared.CreateAccountingBankfeedaccountMappedStr(string{/* values here */})
```

### 

```go
accountingBankfeedaccountMapped := shared.CreateAccountingBankfeedaccountMappedNumber(float64{/* values here */})
```

### 

```go
accountingBankfeedaccountMapped := shared.CreateAccountingBankfeedaccountMappedBoolean(bool{/* values here */})
```

### 

```go
accountingBankfeedaccountMapped := shared.CreateAccountingBankfeedaccountMappedArrayOfAccountingBankfeedaccount5([]shared.AccountingBankfeedaccount5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBankfeedaccountMapped.Type {
	case shared.AccountingBankfeedaccountMappedTypeMapOfAny:
		// accountingBankfeedaccountMapped.MapOfAny is populated
	case shared.AccountingBankfeedaccountMappedTypeStr:
		// accountingBankfeedaccountMapped.Str is populated
	case shared.AccountingBankfeedaccountMappedTypeNumber:
		// accountingBankfeedaccountMapped.Number is populated
	case shared.AccountingBankfeedaccountMappedTypeBoolean:
		// accountingBankfeedaccountMapped.Boolean is populated
	case shared.AccountingBankfeedaccountMappedTypeArrayOfAccountingBankfeedaccount5:
		// accountingBankfeedaccountMapped.ArrayOfAccountingBankfeedaccount5 is populated
}
```
