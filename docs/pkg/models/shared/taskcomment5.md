# TaskComment5


## Supported Types

### TaskComment1

```go
taskComment5 := shared.CreateTaskComment5TaskComment1(shared.TaskComment1{/* values here */})
```

### 

```go
taskComment5 := shared.CreateTaskComment5Str(string{/* values here */})
```

### 

```go
taskComment5 := shared.CreateTaskComment5Number(float64{/* values here */})
```

### 

```go
taskComment5 := shared.CreateTaskComment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskComment5.Type {
	case shared.TaskComment5TypeTaskComment1:
		// taskComment5.TaskComment1 is populated
	case shared.TaskComment5TypeStr:
		// taskComment5.Str is populated
	case shared.TaskComment5TypeNumber:
		// taskComment5.Number is populated
	case shared.TaskComment5TypeBoolean:
		// taskComment5.Boolean is populated
}
```
