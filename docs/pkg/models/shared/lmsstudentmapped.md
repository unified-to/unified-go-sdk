# LmsStudentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsStudentMapped := shared.CreateLmsStudentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsStudentMapped := shared.CreateLmsStudentMappedStr(string{/* values here */})
```

### 

```go
lmsStudentMapped := shared.CreateLmsStudentMappedNumber(float64{/* values here */})
```

### 

```go
lmsStudentMapped := shared.CreateLmsStudentMappedBoolean(bool{/* values here */})
```

### 

```go
lmsStudentMapped := shared.CreateLmsStudentMappedArrayOfLmsStudent5([]shared.LmsStudent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsStudentMapped.Type {
	case shared.LmsStudentMappedTypeMapOfAny:
		// lmsStudentMapped.MapOfAny is populated
	case shared.LmsStudentMappedTypeStr:
		// lmsStudentMapped.Str is populated
	case shared.LmsStudentMappedTypeNumber:
		// lmsStudentMapped.Number is populated
	case shared.LmsStudentMappedTypeBoolean:
		// lmsStudentMapped.Boolean is populated
	case shared.LmsStudentMappedTypeArrayOfLmsStudent5:
		// lmsStudentMapped.ArrayOfLmsStudent5 is populated
}
```
