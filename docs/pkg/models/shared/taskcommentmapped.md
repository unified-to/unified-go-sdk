# TaskCommentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
taskCommentMapped := shared.CreateTaskCommentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
taskCommentMapped := shared.CreateTaskCommentMappedStr(string{/* values here */})
```

### 

```go
taskCommentMapped := shared.CreateTaskCommentMappedNumber(float64{/* values here */})
```

### 

```go
taskCommentMapped := shared.CreateTaskCommentMappedBoolean(bool{/* values here */})
```

### 

```go
taskCommentMapped := shared.CreateTaskCommentMappedArrayOfTaskComment5([]shared.TaskComment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskCommentMapped.Type {
	case shared.TaskCommentMappedTypeMapOfAny:
		// taskCommentMapped.MapOfAny is populated
	case shared.TaskCommentMappedTypeStr:
		// taskCommentMapped.Str is populated
	case shared.TaskCommentMappedTypeNumber:
		// taskCommentMapped.Number is populated
	case shared.TaskCommentMappedTypeBoolean:
		// taskCommentMapped.Boolean is populated
	case shared.TaskCommentMappedTypeArrayOfTaskComment5:
		// taskCommentMapped.ArrayOfTaskComment5 is populated
}
```
