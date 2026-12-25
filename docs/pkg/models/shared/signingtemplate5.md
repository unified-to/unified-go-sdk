# SigningTemplate5


## Supported Types

### SigningTemplate1

```go
signingTemplate5 := shared.CreateSigningTemplate5SigningTemplate1(shared.SigningTemplate1{/* values here */})
```

### 

```go
signingTemplate5 := shared.CreateSigningTemplate5Str(string{/* values here */})
```

### 

```go
signingTemplate5 := shared.CreateSigningTemplate5Number(float64{/* values here */})
```

### 

```go
signingTemplate5 := shared.CreateSigningTemplate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch signingTemplate5.Type {
	case shared.SigningTemplate5TypeSigningTemplate1:
		// signingTemplate5.SigningTemplate1 is populated
	case shared.SigningTemplate5TypeStr:
		// signingTemplate5.Str is populated
	case shared.SigningTemplate5TypeNumber:
		// signingTemplate5.Number is populated
	case shared.SigningTemplate5TypeBoolean:
		// signingTemplate5.Boolean is populated
}
```
