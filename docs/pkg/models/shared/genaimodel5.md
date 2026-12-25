# GenaiModel5


## Supported Types

### GenaiModel1

```go
genaiModel5 := shared.CreateGenaiModel5GenaiModel1(shared.GenaiModel1{/* values here */})
```

### 

```go
genaiModel5 := shared.CreateGenaiModel5Str(string{/* values here */})
```

### 

```go
genaiModel5 := shared.CreateGenaiModel5Number(float64{/* values here */})
```

### 

```go
genaiModel5 := shared.CreateGenaiModel5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiModel5.Type {
	case shared.GenaiModel5TypeGenaiModel1:
		// genaiModel5.GenaiModel1 is populated
	case shared.GenaiModel5TypeStr:
		// genaiModel5.Str is populated
	case shared.GenaiModel5TypeNumber:
		// genaiModel5.Number is populated
	case shared.GenaiModel5TypeBoolean:
		// genaiModel5.Boolean is populated
}
```
