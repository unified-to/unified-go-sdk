# LmsInstructor5


## Supported Types

### LmsInstructor1

```go
lmsInstructor5 := shared.CreateLmsInstructor5LmsInstructor1(shared.LmsInstructor1{/* values here */})
```

### 

```go
lmsInstructor5 := shared.CreateLmsInstructor5Str(string{/* values here */})
```

### 

```go
lmsInstructor5 := shared.CreateLmsInstructor5Number(float64{/* values here */})
```

### 

```go
lmsInstructor5 := shared.CreateLmsInstructor5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsInstructor5.Type {
	case shared.LmsInstructor5TypeLmsInstructor1:
		// lmsInstructor5.LmsInstructor1 is populated
	case shared.LmsInstructor5TypeStr:
		// lmsInstructor5.Str is populated
	case shared.LmsInstructor5TypeNumber:
		// lmsInstructor5.Number is populated
	case shared.LmsInstructor5TypeBoolean:
		// lmsInstructor5.Boolean is populated
}
```
