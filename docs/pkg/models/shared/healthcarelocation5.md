# HealthcareLocation5


## Supported Types

### HealthcareLocation1

```go
healthcareLocation5 := shared.CreateHealthcareLocation5HealthcareLocation1(shared.HealthcareLocation1{/* values here */})
```

### 

```go
healthcareLocation5 := shared.CreateHealthcareLocation5Str(string{/* values here */})
```

### 

```go
healthcareLocation5 := shared.CreateHealthcareLocation5Number(float64{/* values here */})
```

### 

```go
healthcareLocation5 := shared.CreateHealthcareLocation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareLocation5.Type {
	case shared.HealthcareLocation5TypeHealthcareLocation1:
		// healthcareLocation5.HealthcareLocation1 is populated
	case shared.HealthcareLocation5TypeStr:
		// healthcareLocation5.Str is populated
	case shared.HealthcareLocation5TypeNumber:
		// healthcareLocation5.Number is populated
	case shared.HealthcareLocation5TypeBoolean:
		// healthcareLocation5.Boolean is populated
}
```
