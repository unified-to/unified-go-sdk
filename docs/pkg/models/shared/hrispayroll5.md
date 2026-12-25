# HrisPayroll5


## Supported Types

### HrisPayroll1

```go
hrisPayroll5 := shared.CreateHrisPayroll5HrisPayroll1(shared.HrisPayroll1{/* values here */})
```

### 

```go
hrisPayroll5 := shared.CreateHrisPayroll5Str(string{/* values here */})
```

### 

```go
hrisPayroll5 := shared.CreateHrisPayroll5Number(float64{/* values here */})
```

### 

```go
hrisPayroll5 := shared.CreateHrisPayroll5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisPayroll5.Type {
	case shared.HrisPayroll5TypeHrisPayroll1:
		// hrisPayroll5.HrisPayroll1 is populated
	case shared.HrisPayroll5TypeStr:
		// hrisPayroll5.Str is populated
	case shared.HrisPayroll5TypeNumber:
		// hrisPayroll5.Number is populated
	case shared.HrisPayroll5TypeBoolean:
		// hrisPayroll5.Boolean is populated
}
```
