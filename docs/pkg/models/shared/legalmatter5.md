# LegalMatter5


## Supported Types

### LegalMatter1

```go
legalMatter5 := shared.CreateLegalMatter5LegalMatter1(shared.LegalMatter1{/* values here */})
```

### 

```go
legalMatter5 := shared.CreateLegalMatter5Str(string{/* values here */})
```

### 

```go
legalMatter5 := shared.CreateLegalMatter5Number(float64{/* values here */})
```

### 

```go
legalMatter5 := shared.CreateLegalMatter5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalMatter5.Type {
	case shared.LegalMatter5TypeLegalMatter1:
		// legalMatter5.LegalMatter1 is populated
	case shared.LegalMatter5TypeStr:
		// legalMatter5.Str is populated
	case shared.LegalMatter5TypeNumber:
		// legalMatter5.Number is populated
	case shared.LegalMatter5TypeBoolean:
		// legalMatter5.Boolean is populated
}
```
