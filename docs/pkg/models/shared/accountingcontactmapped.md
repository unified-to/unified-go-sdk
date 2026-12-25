# AccountingContactMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingContactMapped := shared.CreateAccountingContactMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingContactMapped := shared.CreateAccountingContactMappedStr(string{/* values here */})
```

### 

```go
accountingContactMapped := shared.CreateAccountingContactMappedNumber(float64{/* values here */})
```

### 

```go
accountingContactMapped := shared.CreateAccountingContactMappedBoolean(bool{/* values here */})
```

### 

```go
accountingContactMapped := shared.CreateAccountingContactMappedArrayOfAccountingContact5([]shared.AccountingContact5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingContactMapped.Type {
	case shared.AccountingContactMappedTypeMapOfAny:
		// accountingContactMapped.MapOfAny is populated
	case shared.AccountingContactMappedTypeStr:
		// accountingContactMapped.Str is populated
	case shared.AccountingContactMappedTypeNumber:
		// accountingContactMapped.Number is populated
	case shared.AccountingContactMappedTypeBoolean:
		// accountingContactMapped.Boolean is populated
	case shared.AccountingContactMappedTypeArrayOfAccountingContact5:
		// accountingContactMapped.ArrayOfAccountingContact5 is populated
}
```
