# AssessmentPackage5


## Supported Types

### AssessmentPackage1

```go
assessmentPackage5 := shared.CreateAssessmentPackage5AssessmentPackage1(shared.AssessmentPackage1{/* values here */})
```

### 

```go
assessmentPackage5 := shared.CreateAssessmentPackage5Str(string{/* values here */})
```

### 

```go
assessmentPackage5 := shared.CreateAssessmentPackage5Number(float64{/* values here */})
```

### 

```go
assessmentPackage5 := shared.CreateAssessmentPackage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch assessmentPackage5.Type {
	case shared.AssessmentPackage5TypeAssessmentPackage1:
		// assessmentPackage5.AssessmentPackage1 is populated
	case shared.AssessmentPackage5TypeStr:
		// assessmentPackage5.Str is populated
	case shared.AssessmentPackage5TypeNumber:
		// assessmentPackage5.Number is populated
	case shared.AssessmentPackage5TypeBoolean:
		// assessmentPackage5.Boolean is populated
}
```
