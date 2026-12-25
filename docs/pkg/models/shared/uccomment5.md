# UcComment5


## Supported Types

### UcComment1

```go
ucComment5 := shared.CreateUcComment5UcComment1(shared.UcComment1{/* values here */})
```

### 

```go
ucComment5 := shared.CreateUcComment5Str(string{/* values here */})
```

### 

```go
ucComment5 := shared.CreateUcComment5Number(float64{/* values here */})
```

### 

```go
ucComment5 := shared.CreateUcComment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucComment5.Type {
	case shared.UcComment5TypeUcComment1:
		// ucComment5.UcComment1 is populated
	case shared.UcComment5TypeStr:
		// ucComment5.Str is populated
	case shared.UcComment5TypeNumber:
		// ucComment5.Number is populated
	case shared.UcComment5TypeBoolean:
		// ucComment5.Boolean is populated
}
```
