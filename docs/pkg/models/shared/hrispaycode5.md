# HrisPaycode5


## Supported Types

### HrisPaycode1

```go
hrisPaycode5 := shared.CreateHrisPaycode5HrisPaycode1(shared.HrisPaycode1{/* values here */})
```

### 

```go
hrisPaycode5 := shared.CreateHrisPaycode5Str(string{/* values here */})
```

### 

```go
hrisPaycode5 := shared.CreateHrisPaycode5Number(float64{/* values here */})
```

### 

```go
hrisPaycode5 := shared.CreateHrisPaycode5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisPaycode5.Type {
	case shared.HrisPaycode5TypeHrisPaycode1:
		// hrisPaycode5.HrisPaycode1 is populated
	case shared.HrisPaycode5TypeStr:
		// hrisPaycode5.Str is populated
	case shared.HrisPaycode5TypeNumber:
		// hrisPaycode5.Number is populated
	case shared.HrisPaycode5TypeBoolean:
		// hrisPaycode5.Boolean is populated
}
```
