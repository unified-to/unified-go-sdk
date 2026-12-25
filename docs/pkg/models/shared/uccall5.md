# UcCall5


## Supported Types

### UcCall1

```go
ucCall5 := shared.CreateUcCall5UcCall1(shared.UcCall1{/* values here */})
```

### 

```go
ucCall5 := shared.CreateUcCall5Str(string{/* values here */})
```

### 

```go
ucCall5 := shared.CreateUcCall5Number(float64{/* values here */})
```

### 

```go
ucCall5 := shared.CreateUcCall5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucCall5.Type {
	case shared.UcCall5TypeUcCall1:
		// ucCall5.UcCall1 is populated
	case shared.UcCall5TypeStr:
		// ucCall5.Str is populated
	case shared.UcCall5TypeNumber:
		// ucCall5.Number is populated
	case shared.UcCall5TypeBoolean:
		// ucCall5.Boolean is populated
}
```
