# HrisEarning5


## Supported Types

### HrisEarning1

```go
hrisEarning5 := shared.CreateHrisEarning5HrisEarning1(shared.HrisEarning1{/* values here */})
```

### 

```go
hrisEarning5 := shared.CreateHrisEarning5Str(string{/* values here */})
```

### 

```go
hrisEarning5 := shared.CreateHrisEarning5Number(float64{/* values here */})
```

### 

```go
hrisEarning5 := shared.CreateHrisEarning5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisEarning5.Type {
	case shared.HrisEarning5TypeHrisEarning1:
		// hrisEarning5.HrisEarning1 is populated
	case shared.HrisEarning5TypeStr:
		// hrisEarning5.Str is populated
	case shared.HrisEarning5TypeNumber:
		// hrisEarning5.Number is populated
	case shared.HrisEarning5TypeBoolean:
		// hrisEarning5.Boolean is populated
}
```
