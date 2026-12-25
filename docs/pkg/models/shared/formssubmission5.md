# FormsSubmission5


## Supported Types

### FormsSubmission1

```go
formsSubmission5 := shared.CreateFormsSubmission5FormsSubmission1(shared.FormsSubmission1{/* values here */})
```

### 

```go
formsSubmission5 := shared.CreateFormsSubmission5Str(string{/* values here */})
```

### 

```go
formsSubmission5 := shared.CreateFormsSubmission5Number(float64{/* values here */})
```

### 

```go
formsSubmission5 := shared.CreateFormsSubmission5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch formsSubmission5.Type {
	case shared.FormsSubmission5TypeFormsSubmission1:
		// formsSubmission5.FormsSubmission1 is populated
	case shared.FormsSubmission5TypeStr:
		// formsSubmission5.Str is populated
	case shared.FormsSubmission5TypeNumber:
		// formsSubmission5.Number is populated
	case shared.FormsSubmission5TypeBoolean:
		// formsSubmission5.Boolean is populated
}
```
