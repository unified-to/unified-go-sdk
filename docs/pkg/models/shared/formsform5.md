# FormsForm5


## Supported Types

### FormsForm1

```go
formsForm5 := shared.CreateFormsForm5FormsForm1(shared.FormsForm1{/* values here */})
```

### 

```go
formsForm5 := shared.CreateFormsForm5Str(string{/* values here */})
```

### 

```go
formsForm5 := shared.CreateFormsForm5Number(float64{/* values here */})
```

### 

```go
formsForm5 := shared.CreateFormsForm5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch formsForm5.Type {
	case shared.FormsForm5TypeFormsForm1:
		// formsForm5.FormsForm1 is populated
	case shared.FormsForm5TypeStr:
		// formsForm5.Str is populated
	case shared.FormsForm5TypeNumber:
		// formsForm5.Number is populated
	case shared.FormsForm5TypeBoolean:
		// formsForm5.Boolean is populated
}
```
