# AccountingPurchaseorderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingPurchaseorderMapped := shared.CreateAccountingPurchaseorderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingPurchaseorderMapped := shared.CreateAccountingPurchaseorderMappedStr(string{/* values here */})
```

### 

```go
accountingPurchaseorderMapped := shared.CreateAccountingPurchaseorderMappedNumber(float64{/* values here */})
```

### 

```go
accountingPurchaseorderMapped := shared.CreateAccountingPurchaseorderMappedBoolean(bool{/* values here */})
```

### 

```go
accountingPurchaseorderMapped := shared.CreateAccountingPurchaseorderMappedArrayOfAccountingPurchaseorder5([]shared.AccountingPurchaseorder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingPurchaseorderMapped.Type {
	case shared.AccountingPurchaseorderMappedTypeMapOfAny:
		// accountingPurchaseorderMapped.MapOfAny is populated
	case shared.AccountingPurchaseorderMappedTypeStr:
		// accountingPurchaseorderMapped.Str is populated
	case shared.AccountingPurchaseorderMappedTypeNumber:
		// accountingPurchaseorderMapped.Number is populated
	case shared.AccountingPurchaseorderMappedTypeBoolean:
		// accountingPurchaseorderMapped.Boolean is populated
	case shared.AccountingPurchaseorderMappedTypeArrayOfAccountingPurchaseorder5:
		// accountingPurchaseorderMapped.ArrayOfAccountingPurchaseorder5 is populated
}
```
