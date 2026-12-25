# LegalTimeentry5


## Supported Types

### LegalTimeentry1

```go
legalTimeentry5 := shared.CreateLegalTimeentry5LegalTimeentry1(shared.LegalTimeentry1{/* values here */})
```

### 

```go
legalTimeentry5 := shared.CreateLegalTimeentry5Str(string{/* values here */})
```

### 

```go
legalTimeentry5 := shared.CreateLegalTimeentry5Number(float64{/* values here */})
```

### 

```go
legalTimeentry5 := shared.CreateLegalTimeentry5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalTimeentry5.Type {
	case shared.LegalTimeentry5TypeLegalTimeentry1:
		// legalTimeentry5.LegalTimeentry1 is populated
	case shared.LegalTimeentry5TypeStr:
		// legalTimeentry5.Str is populated
	case shared.LegalTimeentry5TypeNumber:
		// legalTimeentry5.Number is populated
	case shared.LegalTimeentry5TypeBoolean:
		// legalTimeentry5.Boolean is populated
}
```
