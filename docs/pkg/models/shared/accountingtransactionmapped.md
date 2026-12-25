# AccountingTransactionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingTransactionMapped := shared.CreateAccountingTransactionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingTransactionMapped := shared.CreateAccountingTransactionMappedStr(string{/* values here */})
```

### 

```go
accountingTransactionMapped := shared.CreateAccountingTransactionMappedNumber(float64{/* values here */})
```

### 

```go
accountingTransactionMapped := shared.CreateAccountingTransactionMappedBoolean(bool{/* values here */})
```

### 

```go
accountingTransactionMapped := shared.CreateAccountingTransactionMappedArrayOfAccountingTransaction5([]shared.AccountingTransaction5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingTransactionMapped.Type {
	case shared.AccountingTransactionMappedTypeMapOfAny:
		// accountingTransactionMapped.MapOfAny is populated
	case shared.AccountingTransactionMappedTypeStr:
		// accountingTransactionMapped.Str is populated
	case shared.AccountingTransactionMappedTypeNumber:
		// accountingTransactionMapped.Number is populated
	case shared.AccountingTransactionMappedTypeBoolean:
		// accountingTransactionMapped.Boolean is populated
	case shared.AccountingTransactionMappedTypeArrayOfAccountingTransaction5:
		// accountingTransactionMapped.ArrayOfAccountingTransaction5 is populated
}
```
