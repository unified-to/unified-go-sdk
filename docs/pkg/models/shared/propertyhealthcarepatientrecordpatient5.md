# PropertyHealthcarePatientRecordPatient5


## Supported Types

### PropertyHealthcarePatientRecordPatient1

```go
propertyHealthcarePatientRecordPatient5 := shared.CreatePropertyHealthcarePatientRecordPatient5PropertyHealthcarePatientRecordPatient1(shared.PropertyHealthcarePatientRecordPatient1{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatient5 := shared.CreatePropertyHealthcarePatientRecordPatient5Str(string{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatient5 := shared.CreatePropertyHealthcarePatientRecordPatient5Number(float64{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatient5 := shared.CreatePropertyHealthcarePatientRecordPatient5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyHealthcarePatientRecordPatient5.Type {
	case shared.PropertyHealthcarePatientRecordPatient5TypePropertyHealthcarePatientRecordPatient1:
		// propertyHealthcarePatientRecordPatient5.PropertyHealthcarePatientRecordPatient1 is populated
	case shared.PropertyHealthcarePatientRecordPatient5TypeStr:
		// propertyHealthcarePatientRecordPatient5.Str is populated
	case shared.PropertyHealthcarePatientRecordPatient5TypeNumber:
		// propertyHealthcarePatientRecordPatient5.Number is populated
	case shared.PropertyHealthcarePatientRecordPatient5TypeBoolean:
		// propertyHealthcarePatientRecordPatient5.Boolean is populated
}
```
