# LmsClass5


## Supported Types

### LmsClass1

```go
lmsClass5 := shared.CreateLmsClass5LmsClass1(shared.LmsClass1{/* values here */})
```

### 

```go
lmsClass5 := shared.CreateLmsClass5Str(string{/* values here */})
```

### 

```go
lmsClass5 := shared.CreateLmsClass5Number(float64{/* values here */})
```

### 

```go
lmsClass5 := shared.CreateLmsClass5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsClass5.Type {
	case shared.LmsClass5TypeLmsClass1:
		// lmsClass5.LmsClass1 is populated
	case shared.LmsClass5TypeStr:
		// lmsClass5.Str is populated
	case shared.LmsClass5TypeNumber:
		// lmsClass5.Number is populated
	case shared.LmsClass5TypeBoolean:
		// lmsClass5.Boolean is populated
}
```
