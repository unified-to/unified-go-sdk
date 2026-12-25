# AccountingSalesorder5


## Supported Types

### AccountingSalesorder1

```go
accountingSalesorder5 := shared.CreateAccountingSalesorder5AccountingSalesorder1(shared.AccountingSalesorder1{/* values here */})
```

### 

```go
accountingSalesorder5 := shared.CreateAccountingSalesorder5Str(string{/* values here */})
```

### 

```go
accountingSalesorder5 := shared.CreateAccountingSalesorder5Number(float64{/* values here */})
```

### 

```go
accountingSalesorder5 := shared.CreateAccountingSalesorder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingSalesorder5.Type {
	case shared.AccountingSalesorder5TypeAccountingSalesorder1:
		// accountingSalesorder5.AccountingSalesorder1 is populated
	case shared.AccountingSalesorder5TypeStr:
		// accountingSalesorder5.Str is populated
	case shared.AccountingSalesorder5TypeNumber:
		// accountingSalesorder5.Number is populated
	case shared.AccountingSalesorder5TypeBoolean:
		// accountingSalesorder5.Boolean is populated
}
```
