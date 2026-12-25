# AssessmentOrder5


## Supported Types

### AssessmentOrder1

```go
assessmentOrder5 := shared.CreateAssessmentOrder5AssessmentOrder1(shared.AssessmentOrder1{/* values here */})
```

### 

```go
assessmentOrder5 := shared.CreateAssessmentOrder5Str(string{/* values here */})
```

### 

```go
assessmentOrder5 := shared.CreateAssessmentOrder5Number(float64{/* values here */})
```

### 

```go
assessmentOrder5 := shared.CreateAssessmentOrder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch assessmentOrder5.Type {
	case shared.AssessmentOrder5TypeAssessmentOrder1:
		// assessmentOrder5.AssessmentOrder1 is populated
	case shared.AssessmentOrder5TypeStr:
		// assessmentOrder5.Str is populated
	case shared.AssessmentOrder5TypeNumber:
		// assessmentOrder5.Number is populated
	case shared.AssessmentOrder5TypeBoolean:
		// assessmentOrder5.Boolean is populated
}
```
