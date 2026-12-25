# VerificationRequest5


## Supported Types

### VerificationRequest1

```go
verificationRequest5 := shared.CreateVerificationRequest5VerificationRequest1(shared.VerificationRequest1{/* values here */})
```

### 

```go
verificationRequest5 := shared.CreateVerificationRequest5Str(string{/* values here */})
```

### 

```go
verificationRequest5 := shared.CreateVerificationRequest5Number(float64{/* values here */})
```

### 

```go
verificationRequest5 := shared.CreateVerificationRequest5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch verificationRequest5.Type {
	case shared.VerificationRequest5TypeVerificationRequest1:
		// verificationRequest5.VerificationRequest1 is populated
	case shared.VerificationRequest5TypeStr:
		// verificationRequest5.Str is populated
	case shared.VerificationRequest5TypeNumber:
		// verificationRequest5.Number is populated
	case shared.VerificationRequest5TypeBoolean:
		// verificationRequest5.Boolean is populated
}
```
