# TaskChange5


## Supported Types

### TaskChange1

```go
taskChange5 := shared.CreateTaskChange5TaskChange1(shared.TaskChange1{/* values here */})
```

### 

```go
taskChange5 := shared.CreateTaskChange5Str(string{/* values here */})
```

### 

```go
taskChange5 := shared.CreateTaskChange5Number(float64{/* values here */})
```

### 

```go
taskChange5 := shared.CreateTaskChange5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskChange5.Type {
	case shared.TaskChange5TypeTaskChange1:
		// taskChange5.TaskChange1 is populated
	case shared.TaskChange5TypeStr:
		// taskChange5.Str is populated
	case shared.TaskChange5TypeNumber:
		// taskChange5.Number is populated
	case shared.TaskChange5TypeBoolean:
		// taskChange5.Boolean is populated
}
```
