# AccountingJournal5


## Supported Types

### AccountingJournal1

```go
accountingJournal5 := shared.CreateAccountingJournal5AccountingJournal1(shared.AccountingJournal1{/* values here */})
```

### 

```go
accountingJournal5 := shared.CreateAccountingJournal5Str(string{/* values here */})
```

### 

```go
accountingJournal5 := shared.CreateAccountingJournal5Number(float64{/* values here */})
```

### 

```go
accountingJournal5 := shared.CreateAccountingJournal5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingJournal5.Type {
	case shared.AccountingJournal5TypeAccountingJournal1:
		// accountingJournal5.AccountingJournal1 is populated
	case shared.AccountingJournal5TypeStr:
		// accountingJournal5.Str is populated
	case shared.AccountingJournal5TypeNumber:
		// accountingJournal5.Number is populated
	case shared.AccountingJournal5TypeBoolean:
		// accountingJournal5.Boolean is populated
}
```
