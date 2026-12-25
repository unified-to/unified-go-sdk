# HealthcareMedication5


## Supported Types

### HealthcareMedication1

```go
healthcareMedication5 := shared.CreateHealthcareMedication5HealthcareMedication1(shared.HealthcareMedication1{/* values here */})
```

### 

```go
healthcareMedication5 := shared.CreateHealthcareMedication5Str(string{/* values here */})
```

### 

```go
healthcareMedication5 := shared.CreateHealthcareMedication5Number(float64{/* values here */})
```

### 

```go
healthcareMedication5 := shared.CreateHealthcareMedication5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareMedication5.Type {
	case shared.HealthcareMedication5TypeHealthcareMedication1:
		// healthcareMedication5.HealthcareMedication1 is populated
	case shared.HealthcareMedication5TypeStr:
		// healthcareMedication5.Str is populated
	case shared.HealthcareMedication5TypeNumber:
		// healthcareMedication5.Number is populated
	case shared.HealthcareMedication5TypeBoolean:
		// healthcareMedication5.Boolean is populated
}
```
