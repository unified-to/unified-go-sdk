# GenaiMemory5


## Supported Types

### GenaiMemory1

```go
genaiMemory5 := shared.CreateGenaiMemory5GenaiMemory1(shared.GenaiMemory1{/* values here */})
```

### 

```go
genaiMemory5 := shared.CreateGenaiMemory5Str(string{/* values here */})
```

### 

```go
genaiMemory5 := shared.CreateGenaiMemory5Number(float64{/* values here */})
```

### 

```go
genaiMemory5 := shared.CreateGenaiMemory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiMemory5.Type {
	case shared.GenaiMemory5TypeGenaiMemory1:
		// genaiMemory5.GenaiMemory1 is populated
	case shared.GenaiMemory5TypeStr:
		// genaiMemory5.Str is populated
	case shared.GenaiMemory5TypeNumber:
		// genaiMemory5.Number is populated
	case shared.GenaiMemory5TypeBoolean:
		// genaiMemory5.Boolean is populated
}
```
