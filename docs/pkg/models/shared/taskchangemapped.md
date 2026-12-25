# TaskChangeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
taskChangeMapped := shared.CreateTaskChangeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
taskChangeMapped := shared.CreateTaskChangeMappedStr(string{/* values here */})
```

### 

```go
taskChangeMapped := shared.CreateTaskChangeMappedNumber(float64{/* values here */})
```

### 

```go
taskChangeMapped := shared.CreateTaskChangeMappedBoolean(bool{/* values here */})
```

### 

```go
taskChangeMapped := shared.CreateTaskChangeMappedArrayOfTaskChange5([]shared.TaskChange5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskChangeMapped.Type {
	case shared.TaskChangeMappedTypeMapOfAny:
		// taskChangeMapped.MapOfAny is populated
	case shared.TaskChangeMappedTypeStr:
		// taskChangeMapped.Str is populated
	case shared.TaskChangeMappedTypeNumber:
		// taskChangeMapped.Number is populated
	case shared.TaskChangeMappedTypeBoolean:
		// taskChangeMapped.Boolean is populated
	case shared.TaskChangeMappedTypeArrayOfTaskChange5:
		// taskChangeMapped.ArrayOfTaskChange5 is populated
}
```
