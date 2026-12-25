# LmsActivity5


## Supported Types

### LmsActivity1

```go
lmsActivity5 := shared.CreateLmsActivity5LmsActivity1(shared.LmsActivity1{/* values here */})
```

### 

```go
lmsActivity5 := shared.CreateLmsActivity5Str(string{/* values here */})
```

### 

```go
lmsActivity5 := shared.CreateLmsActivity5Number(float64{/* values here */})
```

### 

```go
lmsActivity5 := shared.CreateLmsActivity5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsActivity5.Type {
	case shared.LmsActivity5TypeLmsActivity1:
		// lmsActivity5.LmsActivity1 is populated
	case shared.LmsActivity5TypeStr:
		// lmsActivity5.Str is populated
	case shared.LmsActivity5TypeNumber:
		// lmsActivity5.Number is populated
	case shared.LmsActivity5TypeBoolean:
		// lmsActivity5.Boolean is populated
}
```
