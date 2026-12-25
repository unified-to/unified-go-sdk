# HealthcareProcedure5


## Supported Types

### HealthcareProcedure1

```go
healthcareProcedure5 := shared.CreateHealthcareProcedure5HealthcareProcedure1(shared.HealthcareProcedure1{/* values here */})
```

### 

```go
healthcareProcedure5 := shared.CreateHealthcareProcedure5Str(string{/* values here */})
```

### 

```go
healthcareProcedure5 := shared.CreateHealthcareProcedure5Number(float64{/* values here */})
```

### 

```go
healthcareProcedure5 := shared.CreateHealthcareProcedure5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareProcedure5.Type {
	case shared.HealthcareProcedure5TypeHealthcareProcedure1:
		// healthcareProcedure5.HealthcareProcedure1 is populated
	case shared.HealthcareProcedure5TypeStr:
		// healthcareProcedure5.Str is populated
	case shared.HealthcareProcedure5TypeNumber:
		// healthcareProcedure5.Number is populated
	case shared.HealthcareProcedure5TypeBoolean:
		// healthcareProcedure5.Boolean is populated
}
```
