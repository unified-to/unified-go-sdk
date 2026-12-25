# LmsCollection5


## Supported Types

### LmsCollection1

```go
lmsCollection5 := shared.CreateLmsCollection5LmsCollection1(shared.LmsCollection1{/* values here */})
```

### 

```go
lmsCollection5 := shared.CreateLmsCollection5Str(string{/* values here */})
```

### 

```go
lmsCollection5 := shared.CreateLmsCollection5Number(float64{/* values here */})
```

### 

```go
lmsCollection5 := shared.CreateLmsCollection5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsCollection5.Type {
	case shared.LmsCollection5TypeLmsCollection1:
		// lmsCollection5.LmsCollection1 is populated
	case shared.LmsCollection5TypeStr:
		// lmsCollection5.Str is populated
	case shared.LmsCollection5TypeNumber:
		// lmsCollection5.Number is populated
	case shared.LmsCollection5TypeBoolean:
		// lmsCollection5.Boolean is populated
}
```
