# AccountingPaymenttermMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingPaymenttermMapped := shared.CreateAccountingPaymenttermMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingPaymenttermMapped := shared.CreateAccountingPaymenttermMappedStr(string{/* values here */})
```

### 

```go
accountingPaymenttermMapped := shared.CreateAccountingPaymenttermMappedNumber(float64{/* values here */})
```

### 

```go
accountingPaymenttermMapped := shared.CreateAccountingPaymenttermMappedBoolean(bool{/* values here */})
```

### 

```go
accountingPaymenttermMapped := shared.CreateAccountingPaymenttermMappedArrayOfAccountingPaymentterm5([]shared.AccountingPaymentterm5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingPaymenttermMapped.Type {
	case shared.AccountingPaymenttermMappedTypeMapOfAny:
		// accountingPaymenttermMapped.MapOfAny is populated
	case shared.AccountingPaymenttermMappedTypeStr:
		// accountingPaymenttermMapped.Str is populated
	case shared.AccountingPaymenttermMappedTypeNumber:
		// accountingPaymenttermMapped.Number is populated
	case shared.AccountingPaymenttermMappedTypeBoolean:
		// accountingPaymenttermMapped.Boolean is populated
	case shared.AccountingPaymenttermMappedTypeArrayOfAccountingPaymentterm5:
		// accountingPaymenttermMapped.ArrayOfAccountingPaymentterm5 is populated
}
```
