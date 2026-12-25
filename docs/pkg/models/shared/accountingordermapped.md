# AccountingOrderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingOrderMapped := shared.CreateAccountingOrderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingOrderMapped := shared.CreateAccountingOrderMappedStr(string{/* values here */})
```

### 

```go
accountingOrderMapped := shared.CreateAccountingOrderMappedNumber(float64{/* values here */})
```

### 

```go
accountingOrderMapped := shared.CreateAccountingOrderMappedBoolean(bool{/* values here */})
```

### 

```go
accountingOrderMapped := shared.CreateAccountingOrderMappedArrayOfAccountingOrder5([]shared.AccountingOrder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingOrderMapped.Type {
	case shared.AccountingOrderMappedTypeMapOfAny:
		// accountingOrderMapped.MapOfAny is populated
	case shared.AccountingOrderMappedTypeStr:
		// accountingOrderMapped.Str is populated
	case shared.AccountingOrderMappedTypeNumber:
		// accountingOrderMapped.Number is populated
	case shared.AccountingOrderMappedTypeBoolean:
		// accountingOrderMapped.Boolean is populated
	case shared.AccountingOrderMappedTypeArrayOfAccountingOrder5:
		// accountingOrderMapped.ArrayOfAccountingOrder5 is populated
}
```
