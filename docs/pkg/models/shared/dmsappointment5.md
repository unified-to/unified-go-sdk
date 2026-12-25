# DmsAppointment5


## Supported Types

### DmsAppointment1

```go
dmsAppointment5 := shared.CreateDmsAppointment5DmsAppointment1(shared.DmsAppointment1{/* values here */})
```

### 

```go
dmsAppointment5 := shared.CreateDmsAppointment5Str(string{/* values here */})
```

### 

```go
dmsAppointment5 := shared.CreateDmsAppointment5Number(float64{/* values here */})
```

### 

```go
dmsAppointment5 := shared.CreateDmsAppointment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsAppointment5.Type {
	case shared.DmsAppointment5TypeDmsAppointment1:
		// dmsAppointment5.DmsAppointment1 is populated
	case shared.DmsAppointment5TypeStr:
		// dmsAppointment5.Str is populated
	case shared.DmsAppointment5TypeNumber:
		// dmsAppointment5.Number is populated
	case shared.DmsAppointment5TypeBoolean:
		// dmsAppointment5.Boolean is populated
}
```
