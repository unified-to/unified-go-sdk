# FormsSubmissionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
formsSubmissionMapped := shared.CreateFormsSubmissionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
formsSubmissionMapped := shared.CreateFormsSubmissionMappedStr(string{/* values here */})
```

### 

```go
formsSubmissionMapped := shared.CreateFormsSubmissionMappedNumber(float64{/* values here */})
```

### 

```go
formsSubmissionMapped := shared.CreateFormsSubmissionMappedBoolean(bool{/* values here */})
```

### 

```go
formsSubmissionMapped := shared.CreateFormsSubmissionMappedArrayOfFormsSubmission5([]shared.FormsSubmission5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch formsSubmissionMapped.Type {
	case shared.FormsSubmissionMappedTypeMapOfAny:
		// formsSubmissionMapped.MapOfAny is populated
	case shared.FormsSubmissionMappedTypeStr:
		// formsSubmissionMapped.Str is populated
	case shared.FormsSubmissionMappedTypeNumber:
		// formsSubmissionMapped.Number is populated
	case shared.FormsSubmissionMappedTypeBoolean:
		// formsSubmissionMapped.Boolean is populated
	case shared.FormsSubmissionMappedTypeArrayOfFormsSubmission5:
		// formsSubmissionMapped.ArrayOfFormsSubmission5 is populated
}
```
