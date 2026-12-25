# HealthcareAllergy5


## Supported Types

### HealthcareAllergy1

```go
healthcareAllergy5 := shared.CreateHealthcareAllergy5HealthcareAllergy1(shared.HealthcareAllergy1{/* values here */})
```

### 

```go
healthcareAllergy5 := shared.CreateHealthcareAllergy5Str(string{/* values here */})
```

### 

```go
healthcareAllergy5 := shared.CreateHealthcareAllergy5Number(float64{/* values here */})
```

### 

```go
healthcareAllergy5 := shared.CreateHealthcareAllergy5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareAllergy5.Type {
	case shared.HealthcareAllergy5TypeHealthcareAllergy1:
		// healthcareAllergy5.HealthcareAllergy1 is populated
	case shared.HealthcareAllergy5TypeStr:
		// healthcareAllergy5.Str is populated
	case shared.HealthcareAllergy5TypeNumber:
		// healthcareAllergy5.Number is populated
	case shared.HealthcareAllergy5TypeBoolean:
		// healthcareAllergy5.Boolean is populated
}
```
