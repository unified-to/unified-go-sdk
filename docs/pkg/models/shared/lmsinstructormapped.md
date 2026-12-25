# LmsInstructorMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsInstructorMapped := shared.CreateLmsInstructorMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsInstructorMapped := shared.CreateLmsInstructorMappedStr(string{/* values here */})
```

### 

```go
lmsInstructorMapped := shared.CreateLmsInstructorMappedNumber(float64{/* values here */})
```

### 

```go
lmsInstructorMapped := shared.CreateLmsInstructorMappedBoolean(bool{/* values here */})
```

### 

```go
lmsInstructorMapped := shared.CreateLmsInstructorMappedArrayOfLmsInstructor5([]shared.LmsInstructor5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsInstructorMapped.Type {
	case shared.LmsInstructorMappedTypeMapOfAny:
		// lmsInstructorMapped.MapOfAny is populated
	case shared.LmsInstructorMappedTypeStr:
		// lmsInstructorMapped.Str is populated
	case shared.LmsInstructorMappedTypeNumber:
		// lmsInstructorMapped.Number is populated
	case shared.LmsInstructorMappedTypeBoolean:
		// lmsInstructorMapped.Boolean is populated
	case shared.LmsInstructorMappedTypeArrayOfLmsInstructor5:
		// lmsInstructorMapped.ArrayOfLmsInstructor5 is populated
}
```
