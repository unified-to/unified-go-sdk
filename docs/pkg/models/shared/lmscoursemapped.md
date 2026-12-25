# LmsCourseMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsCourseMapped := shared.CreateLmsCourseMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsCourseMapped := shared.CreateLmsCourseMappedStr(string{/* values here */})
```

### 

```go
lmsCourseMapped := shared.CreateLmsCourseMappedNumber(float64{/* values here */})
```

### 

```go
lmsCourseMapped := shared.CreateLmsCourseMappedBoolean(bool{/* values here */})
```

### 

```go
lmsCourseMapped := shared.CreateLmsCourseMappedArrayOfLmsCourse5([]shared.LmsCourse5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsCourseMapped.Type {
	case shared.LmsCourseMappedTypeMapOfAny:
		// lmsCourseMapped.MapOfAny is populated
	case shared.LmsCourseMappedTypeStr:
		// lmsCourseMapped.Str is populated
	case shared.LmsCourseMappedTypeNumber:
		// lmsCourseMapped.Number is populated
	case shared.LmsCourseMappedTypeBoolean:
		// lmsCourseMapped.Boolean is populated
	case shared.LmsCourseMappedTypeArrayOfLmsCourse5:
		// lmsCourseMapped.ArrayOfLmsCourse5 is populated
}
```
