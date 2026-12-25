# HealthcareAppointmentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
healthcareAppointmentMapped := shared.CreateHealthcareAppointmentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
healthcareAppointmentMapped := shared.CreateHealthcareAppointmentMappedStr(string{/* values here */})
```

### 

```go
healthcareAppointmentMapped := shared.CreateHealthcareAppointmentMappedNumber(float64{/* values here */})
```

### 

```go
healthcareAppointmentMapped := shared.CreateHealthcareAppointmentMappedBoolean(bool{/* values here */})
```

### 

```go
healthcareAppointmentMapped := shared.CreateHealthcareAppointmentMappedArrayOfHealthcareAppointment5([]shared.HealthcareAppointment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch healthcareAppointmentMapped.Type {
	case shared.HealthcareAppointmentMappedTypeMapOfAny:
		// healthcareAppointmentMapped.MapOfAny is populated
	case shared.HealthcareAppointmentMappedTypeStr:
		// healthcareAppointmentMapped.Str is populated
	case shared.HealthcareAppointmentMappedTypeNumber:
		// healthcareAppointmentMapped.Number is populated
	case shared.HealthcareAppointmentMappedTypeBoolean:
		// healthcareAppointmentMapped.Boolean is populated
	case shared.HealthcareAppointmentMappedTypeArrayOfHealthcareAppointment5:
		// healthcareAppointmentMapped.ArrayOfHealthcareAppointment5 is populated
}
```
