# HrisDevice5


## Supported Types

### HrisDevice1

```go
hrisDevice5 := shared.CreateHrisDevice5HrisDevice1(shared.HrisDevice1{/* values here */})
```

### 

```go
hrisDevice5 := shared.CreateHrisDevice5Str(string{/* values here */})
```

### 

```go
hrisDevice5 := shared.CreateHrisDevice5Number(float64{/* values here */})
```

### 

```go
hrisDevice5 := shared.CreateHrisDevice5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisDevice5.Type {
	case shared.HrisDevice5TypeHrisDevice1:
		// hrisDevice5.HrisDevice1 is populated
	case shared.HrisDevice5TypeStr:
		// hrisDevice5.Str is populated
	case shared.HrisDevice5TypeNumber:
		// hrisDevice5.Number is populated
	case shared.HrisDevice5TypeBoolean:
		// hrisDevice5.Boolean is populated
}
```
