# TaskTask5


## Supported Types

### TaskTask1

```go
taskTask5 := shared.CreateTaskTask5TaskTask1(shared.TaskTask1{/* values here */})
```

### 

```go
taskTask5 := shared.CreateTaskTask5Str(string{/* values here */})
```

### 

```go
taskTask5 := shared.CreateTaskTask5Number(float64{/* values here */})
```

### 

```go
taskTask5 := shared.CreateTaskTask5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskTask5.Type {
	case shared.TaskTask5TypeTaskTask1:
		// taskTask5.TaskTask1 is populated
	case shared.TaskTask5TypeStr:
		// taskTask5.Str is populated
	case shared.TaskTask5TypeNumber:
		// taskTask5.Number is populated
	case shared.TaskTask5TypeBoolean:
		// taskTask5.Boolean is populated
}
```
