# HrisDeduction5


## Supported Types

### HrisDeduction1

```go
hrisDeduction5 := shared.CreateHrisDeduction5HrisDeduction1(shared.HrisDeduction1{/* values here */})
```

### 

```go
hrisDeduction5 := shared.CreateHrisDeduction5Str(string{/* values here */})
```

### 

```go
hrisDeduction5 := shared.CreateHrisDeduction5Number(float64{/* values here */})
```

### 

```go
hrisDeduction5 := shared.CreateHrisDeduction5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisDeduction5.Type {
	case shared.HrisDeduction5TypeHrisDeduction1:
		// hrisDeduction5.HrisDeduction1 is populated
	case shared.HrisDeduction5TypeStr:
		// hrisDeduction5.Str is populated
	case shared.HrisDeduction5TypeNumber:
		// hrisDeduction5.Number is populated
	case shared.HrisDeduction5TypeBoolean:
		// hrisDeduction5.Boolean is populated
}
```
