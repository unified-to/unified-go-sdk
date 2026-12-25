# HrisTimeshift5


## Supported Types

### HrisTimeshift1

```go
hrisTimeshift5 := shared.CreateHrisTimeshift5HrisTimeshift1(shared.HrisTimeshift1{/* values here */})
```

### 

```go
hrisTimeshift5 := shared.CreateHrisTimeshift5Str(string{/* values here */})
```

### 

```go
hrisTimeshift5 := shared.CreateHrisTimeshift5Number(float64{/* values here */})
```

### 

```go
hrisTimeshift5 := shared.CreateHrisTimeshift5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTimeshift5.Type {
	case shared.HrisTimeshift5TypeHrisTimeshift1:
		// hrisTimeshift5.HrisTimeshift1 is populated
	case shared.HrisTimeshift5TypeStr:
		// hrisTimeshift5.Str is populated
	case shared.HrisTimeshift5TypeNumber:
		// hrisTimeshift5.Number is populated
	case shared.HrisTimeshift5TypeBoolean:
		// hrisTimeshift5.Boolean is populated
}
```
