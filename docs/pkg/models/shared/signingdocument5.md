# SigningDocument5


## Supported Types

### SigningDocument1

```go
signingDocument5 := shared.CreateSigningDocument5SigningDocument1(shared.SigningDocument1{/* values here */})
```

### 

```go
signingDocument5 := shared.CreateSigningDocument5Str(string{/* values here */})
```

### 

```go
signingDocument5 := shared.CreateSigningDocument5Number(float64{/* values here */})
```

### 

```go
signingDocument5 := shared.CreateSigningDocument5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch signingDocument5.Type {
	case shared.SigningDocument5TypeSigningDocument1:
		// signingDocument5.SigningDocument1 is populated
	case shared.SigningDocument5TypeStr:
		// signingDocument5.Str is populated
	case shared.SigningDocument5TypeNumber:
		// signingDocument5.Number is populated
	case shared.SigningDocument5TypeBoolean:
		// signingDocument5.Boolean is populated
}
```
