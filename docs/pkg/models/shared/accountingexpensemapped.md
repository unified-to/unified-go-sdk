# AccountingExpenseMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingExpenseMapped := shared.CreateAccountingExpenseMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingExpenseMapped := shared.CreateAccountingExpenseMappedStr(string{/* values here */})
```

### 

```go
accountingExpenseMapped := shared.CreateAccountingExpenseMappedNumber(float64{/* values here */})
```

### 

```go
accountingExpenseMapped := shared.CreateAccountingExpenseMappedBoolean(bool{/* values here */})
```

### 

```go
accountingExpenseMapped := shared.CreateAccountingExpenseMappedArrayOfAccountingExpense5([]shared.AccountingExpense5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingExpenseMapped.Type {
	case shared.AccountingExpenseMappedTypeMapOfAny:
		// accountingExpenseMapped.MapOfAny is populated
	case shared.AccountingExpenseMappedTypeStr:
		// accountingExpenseMapped.Str is populated
	case shared.AccountingExpenseMappedTypeNumber:
		// accountingExpenseMapped.Number is populated
	case shared.AccountingExpenseMappedTypeBoolean:
		// accountingExpenseMapped.Boolean is populated
	case shared.AccountingExpenseMappedTypeArrayOfAccountingExpense5:
		// accountingExpenseMapped.ArrayOfAccountingExpense5 is populated
}
```
