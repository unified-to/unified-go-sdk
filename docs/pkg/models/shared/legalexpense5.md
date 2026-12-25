# LegalExpense5


## Supported Types

### LegalExpense1

```go
legalExpense5 := shared.CreateLegalExpense5LegalExpense1(shared.LegalExpense1{/* values here */})
```

### 

```go
legalExpense5 := shared.CreateLegalExpense5Str(string{/* values here */})
```

### 

```go
legalExpense5 := shared.CreateLegalExpense5Number(float64{/* values here */})
```

### 

```go
legalExpense5 := shared.CreateLegalExpense5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalExpense5.Type {
	case shared.LegalExpense5TypeLegalExpense1:
		// legalExpense5.LegalExpense1 is populated
	case shared.LegalExpense5TypeStr:
		// legalExpense5.Str is populated
	case shared.LegalExpense5TypeNumber:
		// legalExpense5.Number is populated
	case shared.LegalExpense5TypeBoolean:
		// legalExpense5.Boolean is populated
}
```
