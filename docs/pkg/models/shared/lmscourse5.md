# LmsCourse5


## Supported Types

### LmsCourse1

```go
lmsCourse5 := shared.CreateLmsCourse5LmsCourse1(shared.LmsCourse1{/* values here */})
```

### 

```go
lmsCourse5 := shared.CreateLmsCourse5Str(string{/* values here */})
```

### 

```go
lmsCourse5 := shared.CreateLmsCourse5Number(float64{/* values here */})
```

### 

```go
lmsCourse5 := shared.CreateLmsCourse5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsCourse5.Type {
	case shared.LmsCourse5TypeLmsCourse1:
		// lmsCourse5.LmsCourse1 is populated
	case shared.LmsCourse5TypeStr:
		// lmsCourse5.Str is populated
	case shared.LmsCourse5TypeNumber:
		// lmsCourse5.Number is populated
	case shared.LmsCourse5TypeBoolean:
		// lmsCourse5.Boolean is populated
}
```
