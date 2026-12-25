# TaskProjectMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
taskProjectMapped := shared.CreateTaskProjectMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
taskProjectMapped := shared.CreateTaskProjectMappedStr(string{/* values here */})
```

### 

```go
taskProjectMapped := shared.CreateTaskProjectMappedNumber(float64{/* values here */})
```

### 

```go
taskProjectMapped := shared.CreateTaskProjectMappedBoolean(bool{/* values here */})
```

### 

```go
taskProjectMapped := shared.CreateTaskProjectMappedArrayOfTaskProject5([]shared.TaskProject5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskProjectMapped.Type {
	case shared.TaskProjectMappedTypeMapOfAny:
		// taskProjectMapped.MapOfAny is populated
	case shared.TaskProjectMappedTypeStr:
		// taskProjectMapped.Str is populated
	case shared.TaskProjectMappedTypeNumber:
		// taskProjectMapped.Number is populated
	case shared.TaskProjectMappedTypeBoolean:
		// taskProjectMapped.Boolean is populated
	case shared.TaskProjectMappedTypeArrayOfTaskProject5:
		// taskProjectMapped.ArrayOfTaskProject5 is populated
}
```
