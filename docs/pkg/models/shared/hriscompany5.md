# HrisCompany5


## Supported Types

### HrisCompany1

```go
hrisCompany5 := shared.CreateHrisCompany5HrisCompany1(shared.HrisCompany1{/* values here */})
```

### 

```go
hrisCompany5 := shared.CreateHrisCompany5Str(string{/* values here */})
```

### 

```go
hrisCompany5 := shared.CreateHrisCompany5Number(float64{/* values here */})
```

### 

```go
hrisCompany5 := shared.CreateHrisCompany5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisCompany5.Type {
	case shared.HrisCompany5TypeHrisCompany1:
		// hrisCompany5.HrisCompany1 is populated
	case shared.HrisCompany5TypeStr:
		// hrisCompany5.Str is populated
	case shared.HrisCompany5TypeNumber:
		// hrisCompany5.Number is populated
	case shared.HrisCompany5TypeBoolean:
		// hrisCompany5.Boolean is populated
}
```
