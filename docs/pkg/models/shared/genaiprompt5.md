# GenaiPrompt5


## Supported Types

### GenaiPrompt1

```go
genaiPrompt5 := shared.CreateGenaiPrompt5GenaiPrompt1(shared.GenaiPrompt1{/* values here */})
```

### 

```go
genaiPrompt5 := shared.CreateGenaiPrompt5Str(string{/* values here */})
```

### 

```go
genaiPrompt5 := shared.CreateGenaiPrompt5Number(float64{/* values here */})
```

### 

```go
genaiPrompt5 := shared.CreateGenaiPrompt5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiPrompt5.Type {
	case shared.GenaiPrompt5TypeGenaiPrompt1:
		// genaiPrompt5.GenaiPrompt1 is populated
	case shared.GenaiPrompt5TypeStr:
		// genaiPrompt5.Str is populated
	case shared.GenaiPrompt5TypeNumber:
		// genaiPrompt5.Number is populated
	case shared.GenaiPrompt5TypeBoolean:
		// genaiPrompt5.Boolean is populated
}
```
