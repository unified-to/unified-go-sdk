# UcRecording5


## Supported Types

### UcRecording1

```go
ucRecording5 := shared.CreateUcRecording5UcRecording1(shared.UcRecording1{/* values here */})
```

### 

```go
ucRecording5 := shared.CreateUcRecording5Str(string{/* values here */})
```

### 

```go
ucRecording5 := shared.CreateUcRecording5Number(float64{/* values here */})
```

### 

```go
ucRecording5 := shared.CreateUcRecording5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucRecording5.Type {
	case shared.UcRecording5TypeUcRecording1:
		// ucRecording5.UcRecording1 is populated
	case shared.UcRecording5TypeStr:
		// ucRecording5.Str is populated
	case shared.UcRecording5TypeNumber:
		// ucRecording5.Number is populated
	case shared.UcRecording5TypeBoolean:
		// ucRecording5.Boolean is populated
}
```
