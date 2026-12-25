# LegalPracticeareaMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
legalPracticeareaMapped := shared.CreateLegalPracticeareaMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
legalPracticeareaMapped := shared.CreateLegalPracticeareaMappedStr(string{/* values here */})
```

### 

```go
legalPracticeareaMapped := shared.CreateLegalPracticeareaMappedNumber(float64{/* values here */})
```

### 

```go
legalPracticeareaMapped := shared.CreateLegalPracticeareaMappedBoolean(bool{/* values here */})
```

### 

```go
legalPracticeareaMapped := shared.CreateLegalPracticeareaMappedArrayOfLegalPracticearea5([]shared.LegalPracticearea5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalPracticeareaMapped.Type {
	case shared.LegalPracticeareaMappedTypeMapOfAny:
		// legalPracticeareaMapped.MapOfAny is populated
	case shared.LegalPracticeareaMappedTypeStr:
		// legalPracticeareaMapped.Str is populated
	case shared.LegalPracticeareaMappedTypeNumber:
		// legalPracticeareaMapped.Number is populated
	case shared.LegalPracticeareaMappedTypeBoolean:
		// legalPracticeareaMapped.Boolean is populated
	case shared.LegalPracticeareaMappedTypeArrayOfLegalPracticearea5:
		// legalPracticeareaMapped.ArrayOfLegalPracticearea5 is populated
}
```
