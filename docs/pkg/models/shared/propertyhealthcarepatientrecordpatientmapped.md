# PropertyHealthcarePatientRecordPatientMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyHealthcarePatientRecordPatientMapped := shared.CreatePropertyHealthcarePatientRecordPatientMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatientMapped := shared.CreatePropertyHealthcarePatientRecordPatientMappedStr(string{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatientMapped := shared.CreatePropertyHealthcarePatientRecordPatientMappedNumber(float64{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatientMapped := shared.CreatePropertyHealthcarePatientRecordPatientMappedBoolean(bool{/* values here */})
```

### 

```go
propertyHealthcarePatientRecordPatientMapped := shared.CreatePropertyHealthcarePatientRecordPatientMappedArrayOfPropertyHealthcarePatientRecordPatient5([]shared.PropertyHealthcarePatientRecordPatient5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyHealthcarePatientRecordPatientMapped.Type {
	case shared.PropertyHealthcarePatientRecordPatientMappedTypeMapOfAny:
		// propertyHealthcarePatientRecordPatientMapped.MapOfAny is populated
	case shared.PropertyHealthcarePatientRecordPatientMappedTypeStr:
		// propertyHealthcarePatientRecordPatientMapped.Str is populated
	case shared.PropertyHealthcarePatientRecordPatientMappedTypeNumber:
		// propertyHealthcarePatientRecordPatientMapped.Number is populated
	case shared.PropertyHealthcarePatientRecordPatientMappedTypeBoolean:
		// propertyHealthcarePatientRecordPatientMapped.Boolean is populated
	case shared.PropertyHealthcarePatientRecordPatientMappedTypeArrayOfPropertyHealthcarePatientRecordPatient5:
		// propertyHealthcarePatientRecordPatientMapped.ArrayOfPropertyHealthcarePatientRecordPatient5 is populated
}
```
