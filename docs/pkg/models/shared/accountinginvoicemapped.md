# AccountingInvoiceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingInvoiceMapped := shared.CreateAccountingInvoiceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingInvoiceMapped := shared.CreateAccountingInvoiceMappedStr(string{/* values here */})
```

### 

```go
accountingInvoiceMapped := shared.CreateAccountingInvoiceMappedNumber(float64{/* values here */})
```

### 

```go
accountingInvoiceMapped := shared.CreateAccountingInvoiceMappedBoolean(bool{/* values here */})
```

### 

```go
accountingInvoiceMapped := shared.CreateAccountingInvoiceMappedArrayOfAccountingInvoice5([]shared.AccountingInvoice5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingInvoiceMapped.Type {
	case shared.AccountingInvoiceMappedTypeMapOfAny:
		// accountingInvoiceMapped.MapOfAny is populated
	case shared.AccountingInvoiceMappedTypeStr:
		// accountingInvoiceMapped.Str is populated
	case shared.AccountingInvoiceMappedTypeNumber:
		// accountingInvoiceMapped.Number is populated
	case shared.AccountingInvoiceMappedTypeBoolean:
		// accountingInvoiceMapped.Boolean is populated
	case shared.AccountingInvoiceMappedTypeArrayOfAccountingInvoice5:
		// accountingInvoiceMapped.ArrayOfAccountingInvoice5 is populated
}
```
