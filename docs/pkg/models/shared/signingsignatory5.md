# SigningSignatory5


## Supported Types

### SigningSignatory1

```go
signingSignatory5 := shared.CreateSigningSignatory5SigningSignatory1(shared.SigningSignatory1{/* values here */})
```

### 

```go
signingSignatory5 := shared.CreateSigningSignatory5Str(string{/* values here */})
```

### 

```go
signingSignatory5 := shared.CreateSigningSignatory5Number(float64{/* values here */})
```

### 

```go
signingSignatory5 := shared.CreateSigningSignatory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch signingSignatory5.Type {
	case shared.SigningSignatory5TypeSigningSignatory1:
		// signingSignatory5.SigningSignatory1 is populated
	case shared.SigningSignatory5TypeStr:
		// signingSignatory5.Str is populated
	case shared.SigningSignatory5TypeNumber:
		// signingSignatory5.Number is populated
	case shared.SigningSignatory5TypeBoolean:
		// signingSignatory5.Boolean is populated
}
```
