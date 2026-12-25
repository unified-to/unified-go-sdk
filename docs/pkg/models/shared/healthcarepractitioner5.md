# HealthcarePractitioner5


## Supported Types

### HealthcarePractitioner1

```go
healthcarePractitioner5 := shared.CreateHealthcarePractitioner5HealthcarePractitioner1(shared.HealthcarePractitioner1{/* values here */})
```

### 

```go
healthcarePractitioner5 := shared.CreateHealthcarePractitioner5Str(string{/* values here */})
```

### 

```go
healthcarePractitioner5 := shared.CreateHealthcarePractitioner5Number(float64{/* values here */})
```

### 

```go
healthcarePractitioner5 := shared.CreateHealthcarePractitioner5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcarePractitioner5.Type {
	case shared.HealthcarePractitioner5TypeHealthcarePractitioner1:
		// healthcarePractitioner5.HealthcarePractitioner1 is populated
	case shared.HealthcarePractitioner5TypeStr:
		// healthcarePractitioner5.Str is populated
	case shared.HealthcarePractitioner5TypeNumber:
		// healthcarePractitioner5.Number is populated
	case shared.HealthcarePractitioner5TypeBoolean:
		// healthcarePractitioner5.Boolean is populated
}
```
