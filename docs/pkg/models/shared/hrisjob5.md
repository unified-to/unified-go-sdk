# HrisJob5


## Supported Types

### HrisJob1

```go
hrisJob5 := shared.CreateHrisJob5HrisJob1(shared.HrisJob1{/* values here */})
```

### 

```go
hrisJob5 := shared.CreateHrisJob5Str(string{/* values here */})
```

### 

```go
hrisJob5 := shared.CreateHrisJob5Number(float64{/* values here */})
```

### 

```go
hrisJob5 := shared.CreateHrisJob5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisJob5.Type {
	case shared.HrisJob5TypeHrisJob1:
		// hrisJob5.HrisJob1 is populated
	case shared.HrisJob5TypeStr:
		// hrisJob5.Str is populated
	case shared.HrisJob5TypeNumber:
		// hrisJob5.Number is populated
	case shared.HrisJob5TypeBoolean:
		// hrisJob5.Boolean is populated
}
```
