# AccountingJournalMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingJournalMapped := shared.CreateAccountingJournalMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingJournalMapped := shared.CreateAccountingJournalMappedStr(string{/* values here */})
```

### 

```go
accountingJournalMapped := shared.CreateAccountingJournalMappedNumber(float64{/* values here */})
```

### 

```go
accountingJournalMapped := shared.CreateAccountingJournalMappedBoolean(bool{/* values here */})
```

### 

```go
accountingJournalMapped := shared.CreateAccountingJournalMappedArrayOfAccountingJournal5([]shared.AccountingJournal5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingJournalMapped.Type {
	case shared.AccountingJournalMappedTypeMapOfAny:
		// accountingJournalMapped.MapOfAny is populated
	case shared.AccountingJournalMappedTypeStr:
		// accountingJournalMapped.Str is populated
	case shared.AccountingJournalMappedTypeNumber:
		// accountingJournalMapped.Number is populated
	case shared.AccountingJournalMappedTypeBoolean:
		// accountingJournalMapped.Boolean is populated
	case shared.AccountingJournalMappedTypeArrayOfAccountingJournal5:
		// accountingJournalMapped.ArrayOfAccountingJournal5 is populated
}
```
