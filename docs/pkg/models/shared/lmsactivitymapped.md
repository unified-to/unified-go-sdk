# LmsActivityMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsActivityMapped := shared.CreateLmsActivityMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsActivityMapped := shared.CreateLmsActivityMappedStr(string{/* values here */})
```

### 

```go
lmsActivityMapped := shared.CreateLmsActivityMappedNumber(float64{/* values here */})
```

### 

```go
lmsActivityMapped := shared.CreateLmsActivityMappedBoolean(bool{/* values here */})
```

### 

```go
lmsActivityMapped := shared.CreateLmsActivityMappedArrayOfLmsActivity5([]shared.LmsActivity5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsActivityMapped.Type {
	case shared.LmsActivityMappedTypeMapOfAny:
		// lmsActivityMapped.MapOfAny is populated
	case shared.LmsActivityMappedTypeStr:
		// lmsActivityMapped.Str is populated
	case shared.LmsActivityMappedTypeNumber:
		// lmsActivityMapped.Number is populated
	case shared.LmsActivityMappedTypeBoolean:
		// lmsActivityMapped.Boolean is populated
	case shared.LmsActivityMappedTypeArrayOfLmsActivity5:
		// lmsActivityMapped.ArrayOfLmsActivity5 is populated
}
```
