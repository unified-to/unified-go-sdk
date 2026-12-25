# HrisDocument5


## Supported Types

### HrisDocument1

```go
hrisDocument5 := shared.CreateHrisDocument5HrisDocument1(shared.HrisDocument1{/* values here */})
```

### 

```go
hrisDocument5 := shared.CreateHrisDocument5Str(string{/* values here */})
```

### 

```go
hrisDocument5 := shared.CreateHrisDocument5Number(float64{/* values here */})
```

### 

```go
hrisDocument5 := shared.CreateHrisDocument5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisDocument5.Type {
	case shared.HrisDocument5TypeHrisDocument1:
		// hrisDocument5.HrisDocument1 is populated
	case shared.HrisDocument5TypeStr:
		// hrisDocument5.Str is populated
	case shared.HrisDocument5TypeNumber:
		// hrisDocument5.Number is populated
	case shared.HrisDocument5TypeBoolean:
		// hrisDocument5.Boolean is populated
}
```
