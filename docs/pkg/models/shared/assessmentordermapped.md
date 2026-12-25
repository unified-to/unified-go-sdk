# AssessmentOrderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
assessmentOrderMapped := shared.CreateAssessmentOrderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
assessmentOrderMapped := shared.CreateAssessmentOrderMappedStr(string{/* values here */})
```

### 

```go
assessmentOrderMapped := shared.CreateAssessmentOrderMappedNumber(float64{/* values here */})
```

### 

```go
assessmentOrderMapped := shared.CreateAssessmentOrderMappedBoolean(bool{/* values here */})
```

### 

```go
assessmentOrderMapped := shared.CreateAssessmentOrderMappedArrayOfAssessmentOrder5([]shared.AssessmentOrder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch assessmentOrderMapped.Type {
	case shared.AssessmentOrderMappedTypeMapOfAny:
		// assessmentOrderMapped.MapOfAny is populated
	case shared.AssessmentOrderMappedTypeStr:
		// assessmentOrderMapped.Str is populated
	case shared.AssessmentOrderMappedTypeNumber:
		// assessmentOrderMapped.Number is populated
	case shared.AssessmentOrderMappedTypeBoolean:
		// assessmentOrderMapped.Boolean is populated
	case shared.AssessmentOrderMappedTypeArrayOfAssessmentOrder5:
		// assessmentOrderMapped.ArrayOfAssessmentOrder5 is populated
}
```
