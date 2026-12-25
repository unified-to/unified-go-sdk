# AccountingCashflowMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingCashflowMapped := shared.CreateAccountingCashflowMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingCashflowMapped := shared.CreateAccountingCashflowMappedStr(string{/* values here */})
```

### 

```go
accountingCashflowMapped := shared.CreateAccountingCashflowMappedNumber(float64{/* values here */})
```

### 

```go
accountingCashflowMapped := shared.CreateAccountingCashflowMappedBoolean(bool{/* values here */})
```

### 

```go
accountingCashflowMapped := shared.CreateAccountingCashflowMappedArrayOfAccountingCashflow5([]shared.AccountingCashflow5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingCashflowMapped.Type {
	case shared.AccountingCashflowMappedTypeMapOfAny:
		// accountingCashflowMapped.MapOfAny is populated
	case shared.AccountingCashflowMappedTypeStr:
		// accountingCashflowMapped.Str is populated
	case shared.AccountingCashflowMappedTypeNumber:
		// accountingCashflowMapped.Number is populated
	case shared.AccountingCashflowMappedTypeBoolean:
		// accountingCashflowMapped.Boolean is populated
	case shared.AccountingCashflowMappedTypeArrayOfAccountingCashflow5:
		// accountingCashflowMapped.ArrayOfAccountingCashflow5 is populated
}
```
