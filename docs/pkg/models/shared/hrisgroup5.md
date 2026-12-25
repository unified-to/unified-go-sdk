# HrisGroup5


## Supported Types

### HrisGroup1

```go
hrisGroup5 := shared.CreateHrisGroup5HrisGroup1(shared.HrisGroup1{/* values here */})
```

### 

```go
hrisGroup5 := shared.CreateHrisGroup5Str(string{/* values here */})
```

### 

```go
hrisGroup5 := shared.CreateHrisGroup5Number(float64{/* values here */})
```

### 

```go
hrisGroup5 := shared.CreateHrisGroup5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisGroup5.Type {
	case shared.HrisGroup5TypeHrisGroup1:
		// hrisGroup5.HrisGroup1 is populated
	case shared.HrisGroup5TypeStr:
		// hrisGroup5.Str is populated
	case shared.HrisGroup5TypeNumber:
		// hrisGroup5.Number is populated
	case shared.HrisGroup5TypeBoolean:
		// hrisGroup5.Boolean is populated
}
```
