# AccountingAgedreceivableMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingAgedreceivableMapped := shared.CreateAccountingAgedreceivableMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingAgedreceivableMapped := shared.CreateAccountingAgedreceivableMappedStr(string{/* values here */})
```

### 

```go
accountingAgedreceivableMapped := shared.CreateAccountingAgedreceivableMappedNumber(float64{/* values here */})
```

### 

```go
accountingAgedreceivableMapped := shared.CreateAccountingAgedreceivableMappedBoolean(bool{/* values here */})
```

### 

```go
accountingAgedreceivableMapped := shared.CreateAccountingAgedreceivableMappedArrayOfAccountingAgedreceivable5([]shared.AccountingAgedreceivable5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingAgedreceivableMapped.Type {
	case shared.AccountingAgedreceivableMappedTypeMapOfAny:
		// accountingAgedreceivableMapped.MapOfAny is populated
	case shared.AccountingAgedreceivableMappedTypeStr:
		// accountingAgedreceivableMapped.Str is populated
	case shared.AccountingAgedreceivableMappedTypeNumber:
		// accountingAgedreceivableMapped.Number is populated
	case shared.AccountingAgedreceivableMappedTypeBoolean:
		// accountingAgedreceivableMapped.Boolean is populated
	case shared.AccountingAgedreceivableMappedTypeArrayOfAccountingAgedreceivable5:
		// accountingAgedreceivableMapped.ArrayOfAccountingAgedreceivable5 is populated
}
```
