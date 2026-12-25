# AccountingVendorcreditMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingVendorcreditMapped := shared.CreateAccountingVendorcreditMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingVendorcreditMapped := shared.CreateAccountingVendorcreditMappedStr(string{/* values here */})
```

### 

```go
accountingVendorcreditMapped := shared.CreateAccountingVendorcreditMappedNumber(float64{/* values here */})
```

### 

```go
accountingVendorcreditMapped := shared.CreateAccountingVendorcreditMappedBoolean(bool{/* values here */})
```

### 

```go
accountingVendorcreditMapped := shared.CreateAccountingVendorcreditMappedArrayOfAccountingVendorcredit5([]shared.AccountingVendorcredit5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingVendorcreditMapped.Type {
	case shared.AccountingVendorcreditMappedTypeMapOfAny:
		// accountingVendorcreditMapped.MapOfAny is populated
	case shared.AccountingVendorcreditMappedTypeStr:
		// accountingVendorcreditMapped.Str is populated
	case shared.AccountingVendorcreditMappedTypeNumber:
		// accountingVendorcreditMapped.Number is populated
	case shared.AccountingVendorcreditMappedTypeBoolean:
		// accountingVendorcreditMapped.Boolean is populated
	case shared.AccountingVendorcreditMappedTypeArrayOfAccountingVendorcredit5:
		// accountingVendorcreditMapped.ArrayOfAccountingVendorcredit5 is populated
}
```
