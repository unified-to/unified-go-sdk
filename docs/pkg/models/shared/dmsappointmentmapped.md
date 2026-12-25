# DmsAppointmentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsAppointmentMapped := shared.CreateDmsAppointmentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsAppointmentMapped := shared.CreateDmsAppointmentMappedStr(string{/* values here */})
```

### 

```go
dmsAppointmentMapped := shared.CreateDmsAppointmentMappedNumber(float64{/* values here */})
```

### 

```go
dmsAppointmentMapped := shared.CreateDmsAppointmentMappedBoolean(bool{/* values here */})
```

### 

```go
dmsAppointmentMapped := shared.CreateDmsAppointmentMappedArrayOfDmsAppointment5([]shared.DmsAppointment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsAppointmentMapped.Type {
	case shared.DmsAppointmentMappedTypeMapOfAny:
		// dmsAppointmentMapped.MapOfAny is populated
	case shared.DmsAppointmentMappedTypeStr:
		// dmsAppointmentMapped.Str is populated
	case shared.DmsAppointmentMappedTypeNumber:
		// dmsAppointmentMapped.Number is populated
	case shared.DmsAppointmentMappedTypeBoolean:
		// dmsAppointmentMapped.Boolean is populated
	case shared.DmsAppointmentMappedTypeArrayOfDmsAppointment5:
		// dmsAppointmentMapped.ArrayOfDmsAppointment5 is populated
}
```
