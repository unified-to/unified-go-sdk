# AssessmentPackageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
assessmentPackageMapped := shared.CreateAssessmentPackageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
assessmentPackageMapped := shared.CreateAssessmentPackageMappedStr(string{/* values here */})
```

### 

```go
assessmentPackageMapped := shared.CreateAssessmentPackageMappedNumber(float64{/* values here */})
```

### 

```go
assessmentPackageMapped := shared.CreateAssessmentPackageMappedBoolean(bool{/* values here */})
```

### 

```go
assessmentPackageMapped := shared.CreateAssessmentPackageMappedArrayOfAssessmentPackage5([]shared.AssessmentPackage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch assessmentPackageMapped.Type {
	case shared.AssessmentPackageMappedTypeMapOfAny:
		// assessmentPackageMapped.MapOfAny is populated
	case shared.AssessmentPackageMappedTypeStr:
		// assessmentPackageMapped.Str is populated
	case shared.AssessmentPackageMappedTypeNumber:
		// assessmentPackageMapped.Number is populated
	case shared.AssessmentPackageMappedTypeBoolean:
		// assessmentPackageMapped.Boolean is populated
	case shared.AssessmentPackageMappedTypeArrayOfAssessmentPackage5:
		// assessmentPackageMapped.ArrayOfAssessmentPackage5 is populated
}
```
