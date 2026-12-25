# HealthcarePatient5


## Supported Types

### HealthcarePatient1

```go
healthcarePatient5 := shared.CreateHealthcarePatient5HealthcarePatient1(shared.HealthcarePatient1{/* values here */})
```

### 

```go
healthcarePatient5 := shared.CreateHealthcarePatient5Str(string{/* values here */})
```

### 

```go
healthcarePatient5 := shared.CreateHealthcarePatient5Number(float64{/* values here */})
```

### 

```go
healthcarePatient5 := shared.CreateHealthcarePatient5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcarePatient5.Type {
	case shared.HealthcarePatient5TypeHealthcarePatient1:
		// healthcarePatient5.HealthcarePatient1 is populated
	case shared.HealthcarePatient5TypeStr:
		// healthcarePatient5.Str is populated
	case shared.HealthcarePatient5TypeNumber:
		// healthcarePatient5.Number is populated
	case shared.HealthcarePatient5TypeBoolean:
		// healthcarePatient5.Boolean is populated
}
```
