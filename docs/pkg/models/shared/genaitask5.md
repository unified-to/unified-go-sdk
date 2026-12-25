# GenaiTask5


## Supported Types

### GenaiTask1

```go
genaiTask5 := shared.CreateGenaiTask5GenaiTask1(shared.GenaiTask1{/* values here */})
```

### 

```go
genaiTask5 := shared.CreateGenaiTask5Str(string{/* values here */})
```

### 

```go
genaiTask5 := shared.CreateGenaiTask5Number(float64{/* values here */})
```

### 

```go
genaiTask5 := shared.CreateGenaiTask5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiTask5.Type {
	case shared.GenaiTask5TypeGenaiTask1:
		// genaiTask5.GenaiTask1 is populated
	case shared.GenaiTask5TypeStr:
		// genaiTask5.Str is populated
	case shared.GenaiTask5TypeNumber:
		// genaiTask5.Number is populated
	case shared.GenaiTask5TypeBoolean:
		// genaiTask5.Boolean is populated
}
```
