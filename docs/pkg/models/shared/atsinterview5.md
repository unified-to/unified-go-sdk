# AtsInterview5


## Supported Types

### AtsInterview1

```go
atsInterview5 := shared.CreateAtsInterview5AtsInterview1(shared.AtsInterview1{/* values here */})
```

### 

```go
atsInterview5 := shared.CreateAtsInterview5Str(string{/* values here */})
```

### 

```go
atsInterview5 := shared.CreateAtsInterview5Number(float64{/* values here */})
```

### 

```go
atsInterview5 := shared.CreateAtsInterview5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsInterview5.Type {
	case shared.AtsInterview5TypeAtsInterview1:
		// atsInterview5.AtsInterview1 is populated
	case shared.AtsInterview5TypeStr:
		// atsInterview5.Str is populated
	case shared.AtsInterview5TypeNumber:
		// atsInterview5.Number is populated
	case shared.AtsInterview5TypeBoolean:
		// atsInterview5.Boolean is populated
}
```
