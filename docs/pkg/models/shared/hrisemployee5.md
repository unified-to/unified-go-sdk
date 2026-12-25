# HrisEmployee5


## Supported Types

### HrisEmployee1

```go
hrisEmployee5 := shared.CreateHrisEmployee5HrisEmployee1(shared.HrisEmployee1{/* values here */})
```

### 

```go
hrisEmployee5 := shared.CreateHrisEmployee5Str(string{/* values here */})
```

### 

```go
hrisEmployee5 := shared.CreateHrisEmployee5Number(float64{/* values here */})
```

### 

```go
hrisEmployee5 := shared.CreateHrisEmployee5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisEmployee5.Type {
	case shared.HrisEmployee5TypeHrisEmployee1:
		// hrisEmployee5.HrisEmployee1 is populated
	case shared.HrisEmployee5TypeStr:
		// hrisEmployee5.Str is populated
	case shared.HrisEmployee5TypeNumber:
		// hrisEmployee5.Number is populated
	case shared.HrisEmployee5TypeBoolean:
		// hrisEmployee5.Boolean is populated
}
```
