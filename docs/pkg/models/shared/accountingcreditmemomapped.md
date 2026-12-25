# AccountingCreditmemoMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingCreditmemoMapped := shared.CreateAccountingCreditmemoMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingCreditmemoMapped := shared.CreateAccountingCreditmemoMappedStr(string{/* values here */})
```

### 

```go
accountingCreditmemoMapped := shared.CreateAccountingCreditmemoMappedNumber(float64{/* values here */})
```

### 

```go
accountingCreditmemoMapped := shared.CreateAccountingCreditmemoMappedBoolean(bool{/* values here */})
```

### 

```go
accountingCreditmemoMapped := shared.CreateAccountingCreditmemoMappedArrayOfAccountingCreditmemo5([]shared.AccountingCreditmemo5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingCreditmemoMapped.Type {
	case shared.AccountingCreditmemoMappedTypeMapOfAny:
		// accountingCreditmemoMapped.MapOfAny is populated
	case shared.AccountingCreditmemoMappedTypeStr:
		// accountingCreditmemoMapped.Str is populated
	case shared.AccountingCreditmemoMappedTypeNumber:
		// accountingCreditmemoMapped.Number is populated
	case shared.AccountingCreditmemoMappedTypeBoolean:
		// accountingCreditmemoMapped.Boolean is populated
	case shared.AccountingCreditmemoMappedTypeArrayOfAccountingCreditmemo5:
		// accountingCreditmemoMapped.ArrayOfAccountingCreditmemo5 is populated
}
```
