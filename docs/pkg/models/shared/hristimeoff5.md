# HrisTimeoff5


## Supported Types

### HrisTimeoff1

```go
hrisTimeoff5 := shared.CreateHrisTimeoff5HrisTimeoff1(shared.HrisTimeoff1{/* values here */})
```

### 

```go
hrisTimeoff5 := shared.CreateHrisTimeoff5Str(string{/* values here */})
```

### 

```go
hrisTimeoff5 := shared.CreateHrisTimeoff5Number(float64{/* values here */})
```

### 

```go
hrisTimeoff5 := shared.CreateHrisTimeoff5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTimeoff5.Type {
	case shared.HrisTimeoff5TypeHrisTimeoff1:
		// hrisTimeoff5.HrisTimeoff1 is populated
	case shared.HrisTimeoff5TypeStr:
		// hrisTimeoff5.Str is populated
	case shared.HrisTimeoff5TypeNumber:
		// hrisTimeoff5.Number is populated
	case shared.HrisTimeoff5TypeBoolean:
		// hrisTimeoff5.Boolean is populated
}
```
