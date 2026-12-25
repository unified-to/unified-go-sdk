# AccountingProfitlossMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingProfitlossMapped := shared.CreateAccountingProfitlossMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingProfitlossMapped := shared.CreateAccountingProfitlossMappedStr(string{/* values here */})
```

### 

```go
accountingProfitlossMapped := shared.CreateAccountingProfitlossMappedNumber(float64{/* values here */})
```

### 

```go
accountingProfitlossMapped := shared.CreateAccountingProfitlossMappedBoolean(bool{/* values here */})
```

### 

```go
accountingProfitlossMapped := shared.CreateAccountingProfitlossMappedArrayOfAccountingProfitloss5([]shared.AccountingProfitloss5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingProfitlossMapped.Type {
	case shared.AccountingProfitlossMappedTypeMapOfAny:
		// accountingProfitlossMapped.MapOfAny is populated
	case shared.AccountingProfitlossMappedTypeStr:
		// accountingProfitlossMapped.Str is populated
	case shared.AccountingProfitlossMappedTypeNumber:
		// accountingProfitlossMapped.Number is populated
	case shared.AccountingProfitlossMappedTypeBoolean:
		// accountingProfitlossMapped.Boolean is populated
	case shared.AccountingProfitlossMappedTypeArrayOfAccountingProfitloss5:
		// accountingProfitlossMapped.ArrayOfAccountingProfitloss5 is populated
}
```
