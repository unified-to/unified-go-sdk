# AccountingExpensereportMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingExpensereportMapped := shared.CreateAccountingExpensereportMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingExpensereportMapped := shared.CreateAccountingExpensereportMappedStr(string{/* values here */})
```

### 

```go
accountingExpensereportMapped := shared.CreateAccountingExpensereportMappedNumber(float64{/* values here */})
```

### 

```go
accountingExpensereportMapped := shared.CreateAccountingExpensereportMappedBoolean(bool{/* values here */})
```

### 

```go
accountingExpensereportMapped := shared.CreateAccountingExpensereportMappedArrayOfAccountingExpensereport5([]shared.AccountingExpensereport5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingExpensereportMapped.Type {
	case shared.AccountingExpensereportMappedTypeMapOfAny:
		// accountingExpensereportMapped.MapOfAny is populated
	case shared.AccountingExpensereportMappedTypeStr:
		// accountingExpensereportMapped.Str is populated
	case shared.AccountingExpensereportMappedTypeNumber:
		// accountingExpensereportMapped.Number is populated
	case shared.AccountingExpensereportMappedTypeBoolean:
		// accountingExpensereportMapped.Boolean is populated
	case shared.AccountingExpensereportMappedTypeArrayOfAccountingExpensereport5:
		// accountingExpensereportMapped.ArrayOfAccountingExpensereport5 is populated
}
```
