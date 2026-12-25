# HealthcareAppointment5


## Supported Types

### HealthcareAppointment1

```go
healthcareAppointment5 := shared.CreateHealthcareAppointment5HealthcareAppointment1(shared.HealthcareAppointment1{/* values here */})
```

### 

```go
healthcareAppointment5 := shared.CreateHealthcareAppointment5Str(string{/* values here */})
```

### 

```go
healthcareAppointment5 := shared.CreateHealthcareAppointment5Number(float64{/* values here */})
```

### 

```go
healthcareAppointment5 := shared.CreateHealthcareAppointment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareAppointment5.Type {
	case shared.HealthcareAppointment5TypeHealthcareAppointment1:
		// healthcareAppointment5.HealthcareAppointment1 is populated
	case shared.HealthcareAppointment5TypeStr:
		// healthcareAppointment5.Str is populated
	case shared.HealthcareAppointment5TypeNumber:
		// healthcareAppointment5.Number is populated
	case shared.HealthcareAppointment5TypeBoolean:
		// healthcareAppointment5.Boolean is populated
}
```
