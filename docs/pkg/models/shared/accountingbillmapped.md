# AccountingBillMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingBillMapped := shared.CreateAccountingBillMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingBillMapped := shared.CreateAccountingBillMappedStr(string{/* values here */})
```

### 

```go
accountingBillMapped := shared.CreateAccountingBillMappedNumber(float64{/* values here */})
```

### 

```go
accountingBillMapped := shared.CreateAccountingBillMappedBoolean(bool{/* values here */})
```

### 

```go
accountingBillMapped := shared.CreateAccountingBillMappedArrayOfAccountingBill5([]shared.AccountingBill5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingBillMapped.Type {
	case shared.AccountingBillMappedTypeMapOfAny:
		// accountingBillMapped.MapOfAny is populated
	case shared.AccountingBillMappedTypeStr:
		// accountingBillMapped.Str is populated
	case shared.AccountingBillMappedTypeNumber:
		// accountingBillMapped.Number is populated
	case shared.AccountingBillMappedTypeBoolean:
		// accountingBillMapped.Boolean is populated
	case shared.AccountingBillMappedTypeArrayOfAccountingBill5:
		// accountingBillMapped.ArrayOfAccountingBill5 is populated
}
```
