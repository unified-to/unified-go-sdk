# TaskTaskMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
taskTaskMapped := shared.CreateTaskTaskMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
taskTaskMapped := shared.CreateTaskTaskMappedStr(string{/* values here */})
```

### 

```go
taskTaskMapped := shared.CreateTaskTaskMappedNumber(float64{/* values here */})
```

### 

```go
taskTaskMapped := shared.CreateTaskTaskMappedBoolean(bool{/* values here */})
```

### 

```go
taskTaskMapped := shared.CreateTaskTaskMappedArrayOfTaskTask5([]shared.TaskTask5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskTaskMapped.Type {
	case shared.TaskTaskMappedTypeMapOfAny:
		// taskTaskMapped.MapOfAny is populated
	case shared.TaskTaskMappedTypeStr:
		// taskTaskMapped.Str is populated
	case shared.TaskTaskMappedTypeNumber:
		// taskTaskMapped.Number is populated
	case shared.TaskTaskMappedTypeBoolean:
		// taskTaskMapped.Boolean is populated
	case shared.TaskTaskMappedTypeArrayOfTaskTask5:
		// taskTaskMapped.ArrayOfTaskTask5 is populated
}
```
