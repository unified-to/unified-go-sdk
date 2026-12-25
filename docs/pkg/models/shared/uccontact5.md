# UcContact5


## Supported Types

### UcContact1

```go
ucContact5 := shared.CreateUcContact5UcContact1(shared.UcContact1{/* values here */})
```

### 

```go
ucContact5 := shared.CreateUcContact5Str(string{/* values here */})
```

### 

```go
ucContact5 := shared.CreateUcContact5Number(float64{/* values here */})
```

### 

```go
ucContact5 := shared.CreateUcContact5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucContact5.Type {
	case shared.UcContact5TypeUcContact1:
		// ucContact5.UcContact1 is populated
	case shared.UcContact5TypeStr:
		// ucContact5.Str is populated
	case shared.UcContact5TypeNumber:
		// ucContact5.Number is populated
	case shared.UcContact5TypeBoolean:
		// ucContact5.Boolean is populated
}
```
