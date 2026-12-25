# LegalExpenseMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
legalExpenseMapped := shared.CreateLegalExpenseMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
legalExpenseMapped := shared.CreateLegalExpenseMappedStr(string{/* values here */})
```

### 

```go
legalExpenseMapped := shared.CreateLegalExpenseMappedNumber(float64{/* values here */})
```

### 

```go
legalExpenseMapped := shared.CreateLegalExpenseMappedBoolean(bool{/* values here */})
```

### 

```go
legalExpenseMapped := shared.CreateLegalExpenseMappedArrayOfLegalExpense5([]shared.LegalExpense5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalExpenseMapped.Type {
	case shared.LegalExpenseMappedTypeMapOfAny:
		// legalExpenseMapped.MapOfAny is populated
	case shared.LegalExpenseMappedTypeStr:
		// legalExpenseMapped.Str is populated
	case shared.LegalExpenseMappedTypeNumber:
		// legalExpenseMapped.Number is populated
	case shared.LegalExpenseMappedTypeBoolean:
		// legalExpenseMapped.Boolean is populated
	case shared.LegalExpenseMappedTypeArrayOfLegalExpense5:
		// legalExpenseMapped.ArrayOfLegalExpense5 is populated
}
```
