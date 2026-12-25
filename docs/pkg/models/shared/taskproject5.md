# TaskProject5


## Supported Types

### TaskProject1

```go
taskProject5 := shared.CreateTaskProject5TaskProject1(shared.TaskProject1{/* values here */})
```

### 

```go
taskProject5 := shared.CreateTaskProject5Str(string{/* values here */})
```

### 

```go
taskProject5 := shared.CreateTaskProject5Number(float64{/* values here */})
```

### 

```go
taskProject5 := shared.CreateTaskProject5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch taskProject5.Type {
	case shared.TaskProject5TypeTaskProject1:
		// taskProject5.TaskProject1 is populated
	case shared.TaskProject5TypeStr:
		// taskProject5.Str is populated
	case shared.TaskProject5TypeNumber:
		// taskProject5.Number is populated
	case shared.TaskProject5TypeBoolean:
		// taskProject5.Boolean is populated
}
```
