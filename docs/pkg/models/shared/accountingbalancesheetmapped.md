# AccountingBalancesheetMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingBalancesheetMapped := shared.CreateAccountingBalancesheetMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingBalancesheetMapped := shared.CreateAccountingBalancesheetMappedStr(string{/* values here */})
```

### 

```go
accountingBalancesheetMapped := shared.CreateAccountingBalancesheetMappedNumber(float64{/* values here */})
```

### 

```go
accountingBalancesheetMapped := shared.CreateAccountingBalancesheetMappedBoolean(bool{/* values here */})
```

### 

```go
accountingBalancesheetMapped := shared.CreateAccountingBalancesheetMappedArrayOfAccountingBalancesheet5([]shared.AccountingBalancesheet5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBalancesheetMapped.Type {
	case shared.AccountingBalancesheetMappedTypeMapOfAny:
		// accountingBalancesheetMapped.MapOfAny is populated
	case shared.AccountingBalancesheetMappedTypeStr:
		// accountingBalancesheetMapped.Str is populated
	case shared.AccountingBalancesheetMappedTypeNumber:
		// accountingBalancesheetMapped.Number is populated
	case shared.AccountingBalancesheetMappedTypeBoolean:
		// accountingBalancesheetMapped.Boolean is populated
	case shared.AccountingBalancesheetMappedTypeArrayOfAccountingBalancesheet5:
		// accountingBalancesheetMapped.ArrayOfAccountingBalancesheet5 is populated
}
```
