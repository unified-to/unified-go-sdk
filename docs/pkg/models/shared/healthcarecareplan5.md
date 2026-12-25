# HealthcareCareplan5


## Supported Types

### HealthcareCareplan1

```go
healthcareCareplan5 := shared.CreateHealthcareCareplan5HealthcareCareplan1(shared.HealthcareCareplan1{/* values here */})
```

### 

```go
healthcareCareplan5 := shared.CreateHealthcareCareplan5Str(string{/* values here */})
```

### 

```go
healthcareCareplan5 := shared.CreateHealthcareCareplan5Number(float64{/* values here */})
```

### 

```go
healthcareCareplan5 := shared.CreateHealthcareCareplan5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareCareplan5.Type {
	case shared.HealthcareCareplan5TypeHealthcareCareplan1:
		// healthcareCareplan5.HealthcareCareplan1 is populated
	case shared.HealthcareCareplan5TypeStr:
		// healthcareCareplan5.Str is populated
	case shared.HealthcareCareplan5TypeNumber:
		// healthcareCareplan5.Number is populated
	case shared.HealthcareCareplan5TypeBoolean:
		// healthcareCareplan5.Boolean is populated
}
```
