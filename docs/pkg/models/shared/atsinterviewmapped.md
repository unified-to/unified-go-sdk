# AtsInterviewMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsInterviewMapped := shared.CreateAtsInterviewMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsInterviewMapped := shared.CreateAtsInterviewMappedStr(string{/* values here */})
```

### 

```go
atsInterviewMapped := shared.CreateAtsInterviewMappedNumber(float64{/* values here */})
```

### 

```go
atsInterviewMapped := shared.CreateAtsInterviewMappedBoolean(bool{/* values here */})
```

### 

```go
atsInterviewMapped := shared.CreateAtsInterviewMappedArrayOfAtsInterview5([]shared.AtsInterview5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsInterviewMapped.Type {
	case shared.AtsInterviewMappedTypeMapOfAny:
		// atsInterviewMapped.MapOfAny is populated
	case shared.AtsInterviewMappedTypeStr:
		// atsInterviewMapped.Str is populated
	case shared.AtsInterviewMappedTypeNumber:
		// atsInterviewMapped.Number is populated
	case shared.AtsInterviewMappedTypeBoolean:
		// atsInterviewMapped.Boolean is populated
	case shared.AtsInterviewMappedTypeArrayOfAtsInterview5:
		// atsInterviewMapped.ArrayOfAtsInterview5 is populated
}
```
