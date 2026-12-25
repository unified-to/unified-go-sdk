# UcRecordingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucRecordingMapped := shared.CreateUcRecordingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucRecordingMapped := shared.CreateUcRecordingMappedStr(string{/* values here */})
```

### 

```go
ucRecordingMapped := shared.CreateUcRecordingMappedNumber(float64{/* values here */})
```

### 

```go
ucRecordingMapped := shared.CreateUcRecordingMappedBoolean(bool{/* values here */})
```

### 

```go
ucRecordingMapped := shared.CreateUcRecordingMappedArrayOfUcRecording5([]shared.UcRecording5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucRecordingMapped.Type {
	case shared.UcRecordingMappedTypeMapOfAny:
		// ucRecordingMapped.MapOfAny is populated
	case shared.UcRecordingMappedTypeStr:
		// ucRecordingMapped.Str is populated
	case shared.UcRecordingMappedTypeNumber:
		// ucRecordingMapped.Number is populated
	case shared.UcRecordingMappedTypeBoolean:
		// ucRecordingMapped.Boolean is populated
	case shared.UcRecordingMappedTypeArrayOfUcRecording5:
		// ucRecordingMapped.ArrayOfUcRecording5 is populated
}
```
