# LegalPracticearea5


## Supported Types

### LegalPracticearea1

```go
legalPracticearea5 := shared.CreateLegalPracticearea5LegalPracticearea1(shared.LegalPracticearea1{/* values here */})
```

### 

```go
legalPracticearea5 := shared.CreateLegalPracticearea5Str(string{/* values here */})
```

### 

```go
legalPracticearea5 := shared.CreateLegalPracticearea5Number(float64{/* values here */})
```

### 

```go
legalPracticearea5 := shared.CreateLegalPracticearea5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalPracticearea5.Type {
	case shared.LegalPracticearea5TypeLegalPracticearea1:
		// legalPracticearea5.LegalPracticearea1 is populated
	case shared.LegalPracticearea5TypeStr:
		// legalPracticearea5.Str is populated
	case shared.LegalPracticearea5TypeNumber:
		// legalPracticearea5.Number is populated
	case shared.LegalPracticearea5TypeBoolean:
		// legalPracticearea5.Boolean is populated
}
```
