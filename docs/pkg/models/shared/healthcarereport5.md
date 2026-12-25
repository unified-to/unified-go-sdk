# HealthcareReport5


## Supported Types

### HealthcareReport1

```go
healthcareReport5 := shared.CreateHealthcareReport5HealthcareReport1(shared.HealthcareReport1{/* values here */})
```

### 

```go
healthcareReport5 := shared.CreateHealthcareReport5Str(string{/* values here */})
```

### 

```go
healthcareReport5 := shared.CreateHealthcareReport5Number(float64{/* values here */})
```

### 

```go
healthcareReport5 := shared.CreateHealthcareReport5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareReport5.Type {
	case shared.HealthcareReport5TypeHealthcareReport1:
		// healthcareReport5.HealthcareReport1 is populated
	case shared.HealthcareReport5TypeStr:
		// healthcareReport5.Str is populated
	case shared.HealthcareReport5TypeNumber:
		// healthcareReport5.Number is populated
	case shared.HealthcareReport5TypeBoolean:
		// healthcareReport5.Boolean is populated
}
```
