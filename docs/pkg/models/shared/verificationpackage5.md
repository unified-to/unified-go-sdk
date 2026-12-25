# VerificationPackage5


## Supported Types

### VerificationPackage1

```go
verificationPackage5 := shared.CreateVerificationPackage5VerificationPackage1(shared.VerificationPackage1{/* values here */})
```

### 

```go
verificationPackage5 := shared.CreateVerificationPackage5Str(string{/* values here */})
```

### 

```go
verificationPackage5 := shared.CreateVerificationPackage5Number(float64{/* values here */})
```

### 

```go
verificationPackage5 := shared.CreateVerificationPackage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch verificationPackage5.Type {
	case shared.VerificationPackage5TypeVerificationPackage1:
		// verificationPackage5.VerificationPackage1 is populated
	case shared.VerificationPackage5TypeStr:
		// verificationPackage5.Str is populated
	case shared.VerificationPackage5TypeNumber:
		// verificationPackage5.Number is populated
	case shared.VerificationPackage5TypeBoolean:
		// verificationPackage5.Boolean is populated
}
```
