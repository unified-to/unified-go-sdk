# AccountingQuoteMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingQuoteMapped := shared.CreateAccountingQuoteMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingQuoteMapped := shared.CreateAccountingQuoteMappedStr(string{/* values here */})
```

### 

```go
accountingQuoteMapped := shared.CreateAccountingQuoteMappedNumber(float64{/* values here */})
```

### 

```go
accountingQuoteMapped := shared.CreateAccountingQuoteMappedBoolean(bool{/* values here */})
```

### 

```go
accountingQuoteMapped := shared.CreateAccountingQuoteMappedArrayOfAccountingQuote5([]shared.AccountingQuote5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingQuoteMapped.Type {
	case shared.AccountingQuoteMappedTypeMapOfAny:
		// accountingQuoteMapped.MapOfAny is populated
	case shared.AccountingQuoteMappedTypeStr:
		// accountingQuoteMapped.Str is populated
	case shared.AccountingQuoteMappedTypeNumber:
		// accountingQuoteMapped.Number is populated
	case shared.AccountingQuoteMappedTypeBoolean:
		// accountingQuoteMapped.Boolean is populated
	case shared.AccountingQuoteMappedTypeArrayOfAccountingQuote5:
		// accountingQuoteMapped.ArrayOfAccountingQuote5 is populated
}
```
