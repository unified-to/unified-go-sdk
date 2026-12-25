# HrisLocation5


## Supported Types

### HrisLocation1

```go
hrisLocation5 := shared.CreateHrisLocation5HrisLocation1(shared.HrisLocation1{/* values here */})
```

### 

```go
hrisLocation5 := shared.CreateHrisLocation5Str(string{/* values here */})
```

### 

```go
hrisLocation5 := shared.CreateHrisLocation5Number(float64{/* values here */})
```

### 

```go
hrisLocation5 := shared.CreateHrisLocation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisLocation5.Type {
	case shared.HrisLocation5TypeHrisLocation1:
		// hrisLocation5.HrisLocation1 is populated
	case shared.HrisLocation5TypeStr:
		// hrisLocation5.Str is populated
	case shared.HrisLocation5TypeNumber:
		// hrisLocation5.Number is populated
	case shared.HrisLocation5TypeBoolean:
		// hrisLocation5.Boolean is populated
}
```
