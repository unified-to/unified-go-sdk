# LmsStudent5


## Supported Types

### LmsStudent1

```go
lmsStudent5 := shared.CreateLmsStudent5LmsStudent1(shared.LmsStudent1{/* values here */})
```

### 

```go
lmsStudent5 := shared.CreateLmsStudent5Str(string{/* values here */})
```

### 

```go
lmsStudent5 := shared.CreateLmsStudent5Number(float64{/* values here */})
```

### 

```go
lmsStudent5 := shared.CreateLmsStudent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsStudent5.Type {
	case shared.LmsStudent5TypeLmsStudent1:
		// lmsStudent5.LmsStudent1 is populated
	case shared.LmsStudent5TypeStr:
		// lmsStudent5.Str is populated
	case shared.LmsStudent5TypeNumber:
		// lmsStudent5.Number is populated
	case shared.LmsStudent5TypeBoolean:
		// lmsStudent5.Boolean is populated
}
```
